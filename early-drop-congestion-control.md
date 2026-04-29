# PDCP Early-Drop Congestion Control for OpenAirInterface 5G

## Table of Contents

1. [The Problem](#1-the-problem)
2. [Background: OAI Architecture](#2-background-oai-architecture)
3. [Root Cause Analysis](#3-root-cause-analysis)
4. [Solution Overview](#4-solution-overview)
5. [Modified Files Summary](#5-modified-files-summary)
6. [Monolithic / DU-Colocated Path (Detailed)](#6-monolithic--du-colocated-path-detailed)
7. [CU/DU F1 Split Path (Detailed)](#7-cudu-f1-split-path-detailed)
8. [GTP-U Changes: DDDS Infrastructure](#8-gtp-u-changes-ddds-infrastructure)
9. [Tunable Parameters](#9-tunable-parameters)
   - [9.1 Parameter Reference](#91-parameter-reference)
   - [9.2 DDDS Frequency Optimization Model](#92-ddds-frequency-optimization-model)
   - [9.3 Tuning Guidelines](#93-tuning-guidelines)
10. [How to Test](#10-how-to-test)
11. [Log Messages Reference](#11-log-messages-reference)
12. [FAQ / Design Decisions](#12-faq--design-decisions)

---

## 1. The Problem

When a downlink (DL) sender exceeds the air-interface capacity, PDCP SDUs get Sequence Number (SN) and queue up in the RLC TX buffer. Once the RLC buffer is full, newly arriving SDUs are silently rejected by RLC.

**The critical issue:** By the time RLC rejects an SDU, PDCP has already assigned it a
SN. That SN is now "consumed" but will never be transmitted over the
air. The UE sees a gap in the SN sequence, starts a **t-Reordering timer** (typically
100 ms), and holds all subsequent correctly-received packets in a reordering buffer, waiting
for the "missing" SN that will never arrive. This create a big burst that can overflow the UE buffer.

**Cascading failure:**

```
Sender → gNB PDCP (assigns SN) → RLC buffer (full → rejects) → SN gap
                                                                              ↓
                                              UE holds packets in reorder buffer
                                                                              ↓
                                              t-Reordering expires (100ms)
                                                                              ↓
                                              UE delivers burst of held packets
                                                                              ↓
                                              UE application buffer overflows
                                                                              ↓
                                              Packet loss, throughput collapse
```

This causes periodic throughput oscillations.

---

## 2. Background: OAI Architecture

### 2.1 Protocol Stack (Downlink)

An IP packet from the core network traverses these layers before reaching the UE:

```
Core Network (UPF)
       ↓  IP packet
    GTP-U tunnel
       ↓  GTP-U encapsulated
    SDAP (QoS mapping)
       ↓
    PDCP (ciphering, integrity, SN assignment)
       ↓  PDCP PDU (with SN header)
    RLC  (segmentation, ARQ, TX buffer)
       ↓  RLC PDUs
    MAC  (scheduling, HARQ)
       ↓  Transport Blocks
    PHY  (modulation, coding, radio transmission)
       ↓  Over the air
    UE
```

### 2.2 Deployment Modes

OAI supports two main deployment modes:

**Monolithic gNB:** All layers (PDCP, RLC, MAC, PHY) run in a single process. PDCP can
directly query RLC's buffer state because they share memory.

```
┌─────────────────────┐
│   Monolithic gNB    │
│  ┌───────────────┐  │
│  │  GTP-U / SDAP │  │
│  │     PDCP      │  │  ← Can directly call nr_rlc_get_available_tx_space()
│  │     RLC       │  │
│  │     MAC       │  │
│  │     PHY       │  │
│  └───────────────┘  │
└─────────────────────┘
```

**CU/DU F1 Split (3GPP Option 2):** PDCP runs on the **Central Unit (CU)** and RLC/MAC/PHY
run on the **Distributed Unit (DU)**. They communicate over the **F1 interface** using
GTP-U tunnels.

```
┌──────────────┐              ┌──────────────┐
│      CU      │   F1-U       │      DU      │
│  ┌────────┐  │  (GTP-U)     │  ┌────────┐  │
│  │ GTP-U  │◄─┼──────────────┼─►│ GTP-U  │  │
│  │  SDAP  │  │              │  │  RLC   │  │
│  │  PDCP  │  │              │  │  MAC   │  │
│  └────────┘  │              │  │  PHY   │  │
└──────────────┘              │  └────────┘  │
                              └──────────────┘
```

In F1 split mode, PDCP on the CU can't directly query RLC on the DU.
Instead, the DU reports its RLC buffer state back to the CU using **DL Data Delivery
Status (DDDS)** messages embedded in GTP-U NR-RAN extension headers, as defined in
**3GPP TS 38.425**.

### 2.3 Key Data Structures

**RLC TX Buffer:** Configured via `RLC_TX_MAXSIZE = 10,000,000` bytes (10 MB) passed to
the RLC constructor. However, AM-mode entities apply an internal ×5 multiplier
(`ret->tx_maxsize = tx_maxsize * 5` in `new_nr_rlc_entity_am()`), giving an **effective
buffer of 50 MB per AM bearer**. UM-mode entities use the value as-is (10 MB). With 5 AM
DRBs active, total RLC TX capacity is up to 250 MB. The RLC entity rejects a new SDU if
`current_tx_size + sdu_size > tx_maxsize`.

**PDCP SN:** A monotonically increasing sequence number assigned to each SDU in
`rb->process_sdu()`. Once assigned, it cannot be "unassigned." If the SDU is later
rejected by RLC, that SN is lost — creating a gap visible to the UE.

### 2.4 The DL Data Delivery Status (DDDS) Protocol

Defined in TS 38.425, Section 5.5.2.2, DDDS is a GTP-U message with PDU type 1 in the
NR-RAN Container extension header. Its key field is **desired_buffer_size** — the number of
bytes the DU's RLC can still accept.

In OAI, the DU generates a DDDS every 5th DL packet (when `NR-U SN % 5 == 0`). This value
travels from DU → CU via a GTP-U packet with no user-data payload (just the extension
header). The CU stores the reported value and uses it for drop decisions.

---

## 3. Root Cause Analysis

### 3.1 Why High-Threshold ON/OFF Dropping Fails

A naive high-threshold approach — "drop if buffer < X" with `X` far from full buffer —
causes oscillation:

1. Buffer is above threshold → all packets pass → buffer fills rapidly (sender >> air rate)
2. Buffer drops below threshold → all packets dropped → buffer drains (air rate empties it)
3. Buffer goes above threshold again → cycle repeats

This ON/OFF oscillation creates **bursts**: during the "pass" phase, many SDUs enter the
pipeline simultaneously. Some arrive at RLC just as it fills up → rejected after SN
assignment → SN gaps → UE stall.

The current CU implementation therefore uses a conservative low threshold (5 MB) and keeps
the key safety rule: if dropping is needed, drop pre-SN.

### 3.2 The SN Gap Problem (Core Issue)

The fundamental issue is the **ordering** of operations in the original code:

```c
// Original flow in nr_pdcp_data_req_drb():
int pdu_size = rb->process_sdu(rb, ...);  // Step 1: Assigns PDCP SN
deliver_pdu_cb(NULL, ue_id, ...);          // Step 2: Sends to RLC via GTP-U
// If RLC rejects at step 2, the SN from step 1 is wasted
```

The solution: **drop BEFORE step 1** (before `process_sdu`), using buffer-level information
to predict whether RLC will accept the SDU.

### 3.3 Additional Problem: DDDS Staleness (CU/DU Split Only)

In CU/DU split mode, the CU relies on DDDS reports from the DU. These reports become
**stale** in several scenarios:

- **Kubernetes networking:** Extra latency on the veth-pair/bridge path delays DDDS delivery. By
  the time a DDDS arrives at the CU, the DU buffer state may have changed significantly.

- **End-of-traffic stall:** When a UDP flood (e.g., iperf3) ends, the DU's RLC drains in
  microseconds. But no new DL packets arrive to trigger fresh DDDS reports. The CU still
  holds the last (stale) DDDS, which reported a mostly-full buffer. Any subsequent packets
  (e.g., iperf3's TCP control exchange for final results) get dropped based on this stale
  data. Since TCP only retransmits ~10-12 times, it never reaches the staleness escape
  threshold → iperf3 hangs forever.

---

## 4. Solution Overview

The solution is a **pre-SN-assignment early drop** mechanism with different strategies for
each deployment mode:

### 4.1 Monolithic / DU-Colocated Mode

Simple and direct: query `nr_rlc_get_available_tx_space()` (which returns bytes remaining
in the RLC TX buffer), and drop the SDU if there isn't enough room for the packet itself
plus `ED_MONO_DROP_MARGIN` (default 50 KB) of thread-scheduling slack.

The margin only needs to cover the **thread-race window** — the maximum number of bytes
that competing threads could enqueue between the availability check and the actual
`deliver_pdu` call. Since PDCP and RLC share memory there is no network delay. At a
typical 14 500 pps rate and a ≤ 4 ms scheduler quantum the worst-case in-race data is
≤ 4 ms × sender_rate, which at 200 Mbps is 100 KB. 50 KB covers most deployments;
for very high bitrate (> 1 Gbps, many UEs) raise it to 256 KB. For low bitrate
(< 10 Mbps) even 5–10 KB is sufficient.

### 4.2 CU/DU F1 Split Mode

A sophisticated multi-layer approach:

1. **DDDS collection:** The DU reports RLC buffer availability via DDDS, stored in the
   GTP-U bearer context.

2. **Binary threshold drop:** If DU-reported available buffer is below
   `ED_CU_DROP_THRESHOLD`, the CU drops the SDU before PDCP SN assignment.
   Unlike the monolithic case the threshold must absorb **network delay staleness**,
   not merely a thread-race. The minimum safe value is:
   $$T_{\min} = (R - C) \times \tau, \quad \tau = D_{F1} + N \cdot p / R$$
   where $D_{F1}$ is one-way F1 delay, $N$ = DDDS period, $p$ = packet size,
   $R$ = sender rate, $C$ = air rate. For typical numbers (D=5 ms, N=5,
   p=1400 B, R=200 Mbps, C=118 Mbps) $T_{\min} \approx$ **54 KB**, not 5 MB.

3. **Staleness escape:** After 100 consecutive drops without a new DDDS, one SDU is let
   through to trigger a fresh DDDS from the DU ("probe packet").

4. **Stale hard-drop override:** After 500 packets without a DDDS update, the CU forces
   drop behavior (still with escape probes), because stale DDDS can no longer be trusted.

5. **Time-based DDDS expiry (100 ms):** After 100 ms with no DDDS update, ALL packets are
   let through (DDDS is considered invalid). This handles end-of-traffic scenarios where
   iperf3's TCP control packets would otherwise be permanently blocked.

### 4.3 Visual Summary

```
Available     │
Buffer Space  │
(RLC TX)      │
              │
50 MB ────────┤  ← RLC buffer capacity (50 MB per AM bearer; UM: 10 MB)
              │  All packets pass (no dropping)
              │
              │
 5 MB ────────┤  ← ED_CU_DROP_THRESHOLD: binary drop threshold
              │  Below threshold: drop all SDUs pre-SN
              │  Except: every 100th drop, one "probe" passes
              │  (staleness escape)
 0 MB ────────┤  ← RLC buffer completely full
```

---

## 5. Modified Files Summary

Latest local (unstaged) changes touch **two source files**:

| File                                        | Purpose               | Changes                                                                                                                |
| ------------------------------------------- | --------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| `openair2/LAYER2/nr_pdcp/nr_pdcp_oai_api.c` | PDCP API (main logic) | CU early-drop changed from two-tier/proportional to binary threshold; log format update; SDAP call signature alignment |
| `openair3/ocp-gtpu/gtp_itf.cpp`             | GTP-U tunneling       | Unused-parameter cleanup casts (`(void)`) in several handlers (no functional DDDS behavior change)                     |

---

## 6. Monolithic

### 6.1 Where the Code Lives

All early-drop logic lives in the function `nr_pdcp_data_req_drb()` in
`openair2/LAYER2/nr_pdcp/nr_pdcp_oai_api.c`. This function is called for every downlink DRB
(Data Radio Bearer) SDU — i.e., every IP packet going to a UE.

### 6.2 The LCID Cache

Before querying RLC, we need to know the **Logical Channel ID (LCID)** corresponding to
the DRB. OAI's PDCP uses `(ue_id, drb_id)` identifiers while RLC uses `(rlc_ue_id, lcid)`.
The mapping requires a scan (`nr_rlc_get_lcid_from_rb()`), which is too expensive to do
per packet.

**Solution:** A direct mapped cache with 32 slots, indexed by `(ue_id XOR drb_id) & 31`.
Collisions simply evict the old entry. The first packet per bearer pays the scan cost;
all subsequent packets are a single array lookup.

```c
#define ED_CACHE_SLOTS 32
typedef struct {
  ue_id_t pdcp_ue_id;       // Key part 1
  int drb_id;                // Key part 2
  ue_id_t rlc_ue_id;        // Cached resolved RLC UE ID
  logical_chan_id_t lcid;    // Cached resolved LCID (0 = invalid)
  // ... (CU-specific fields omitted for monolithic)
} ed_cache_entry_t;
static ed_cache_entry_t ed_cache[ED_CACHE_SLOTS];
```

Cache lookup:

```c
int idx = ed_cache_idx(ue_id, rb_id);  // Hash function: XOR + mask
ed_cache_entry_t *ce = &ed_cache[idx];

if (ce->pdcp_ue_id == ue_id && ce->drb_id == rb_id && ce->lcid != 0) {
    // Cache hit — use cached rlc_ue_id and lcid
} else {
    // Cache miss — resolve via nr_rlc_get_lcid_from_rb(), populate cache
}
```

### 6.3 The Drop Decision

Once we have the LCID, we call `nr_rlc_get_available_tx_space(rlc_ue_id, lcid)` which
returns the number of bytes still available in the RLC TX buffer. The drop check:

```c
available = nr_rlc_get_available_tx_space(rlc_ue_id, lcid);
if (available < (int)sdu_buffer_size + ED_MONO_DROP_MARGIN)
    return 1;  // Drop: not enough room for this SDU + thread-race margin
```

`ED_MONO_DROP_MARGIN` (default 50 KB) is the **thread-scheduling slack** — the maximum
bytes that other threads could enqueue between the `nr_rlc_get_available_tx_space()` call
and the moment the SDU actually enters the RLC queue. This is fundamentally different
from the CU threshold, which must cover network delay + DDDS staleness (see §7.2).

**Bitrate dependence:** the in-race volume scales with sender rate:
$$\text{margin} \geq t_{\text{quantum}} \times R / 8 \quad \text{bytes}$$
For a 4 ms scheduler quantum at 200 Mbps that is ~100 KB; 50 KB is therefore
near-optimal for that regime. Scale it proportionally if sender rate changes.

### 6.4 Weak Stubs for CU Builds

In CU-only builds (e.g., `nr-cuup`), RLC is not linked. To prevent linker errors, the
code provides **weak symbol** stubs that return safe defaults:

```c
__attribute__((weak)) int nr_rlc_get_available_tx_space(...)
{
    return -1;  // "not available" → triggers the break, SDU passes through
}
```

When RLC is linked (monolithic or DU builds), the real implementation overrides these.

---

## 7. CU/DU F1 Split Path (Detailed)

### 7.1 How the CU Gets Buffer Information

Since RLC lives on the DU, the CU cannot call `nr_rlc_get_available_tx_space()` directly.
Instead:

1. The DU generates a DDDS message every 5th DL packet (see Section 8).
2. The DDDS travels from DU → CU via GTP-U with NR-RAN container extension header.
3. The CU's GTP-U receiver parses the `desired_buffer_size` field and stores it in the
   `gtpv1u_bearer_t` struct.
4. PDCP on the CU calls `gtpv1u_get_ddds_info()` to retrieve the latest value.

```c
// In nr_pdcp_data_req_drb(), CU path:
uint32_t ddds_seq = 0;
int raw_ddds = gtpv1u_get_ddds_info(CUuniqInstance, ue_id, rb_id, &ddds_seq);
// raw_ddds = bytes available in DU's RLC TX buffer
// ddds_seq = monotonic counter incremented on each DDDS reception
```

### 7.2 Binary Threshold Drop Logic

The CU path uses a single binary threshold:

- If `available >= ED_CU_DROP_THRESHOLD`: pass SDU
- If `available < ED_CU_DROP_THRESHOLD`: drop SDU **before SN assignment**

All drops are pre-SN, so dropped SDUs never create SN gaps at the UE.

#### Threshold derivation

Unlike the monolithic margin (which only covers a thread-scheduling race),
the CU threshold must account for **DDDS staleness** — the buffer can change
significantly while the CU's view is outdated. The DDDS information age at the CU is:

$$\tau = D_{F1} + \frac{N \cdot p}{R}$$

During that window the buffer fills at the excess rate $(R - C)$, so the minimum safe
threshold is:

$$T_{\min} = (R - C) \times \tau = (R - C)\left(D_{F1} + \frac{N \cdot p}{R}\right)$$

**Example** — typical small-cell F1 (physical cable, containers):

| Parameter          | Value                 |
| ------------------ | --------------------- |
| $D_{F1}$ (one-way) | 5 ms                  |
| $N$ (DDDS period)  | 5 packets             |
| $p$                | 1 400 B               |
| $R$ (sender)       | 200 Mbps = 25 MB/s    |
| $C$ (air rate)     | 118 Mbps ≈ 14.75 MB/s |
| **$T_{\min}$**     | **≈ 54 KB**           |

For a Kubernetes cluster with slower inter-node networking ($D_{F1} \approx 20\,\text{ms}$):
$$T_{\min} \approx (25 - 14.75) \times 10^6 \times 0.020 = 205\,\text{KB}$$

The current default of 5 MB is **~40× to ~100× larger than necessary**; it was
chosen as a safe starting point before the model was formalized. A practical
starting point for tuning is **256 KB–512 KB**, leaving a 2–10× safety factor
over $T_{\min}$ to absorb measurement noise.

### 7.3 Staleness Detection and Escape

DDDS reports can become stale. The system tracks this with two counters per cache entry:

- **`drops_since_seq_change`:** Incremented on each drop. Reset when a new DDDS arrives
  (i.e., `ddds_seq` changes). When this reaches `ED_CU_STALE_ESCAPE` (100), one packet
  is let through as a "probe."

- **`total_since_seq_change`:** Counts all packets (not just drops) since the last DDDS
  update. When this reaches `ED_CU_STALE_HARD` (500), the system treats the buffer as
  full by forcing `available = 0` (drop path + escape probes).

**Why the probe is needed:** If ALL packets are dropped, the DU receives no DL data, and
therefore generates no DDDS. The CU never gets a fresh report → permanent deadlock.
The probe breaks this cycle: it triggers the DU to send a fresh DDDS.

### 7.4 Time-Based DDDS Expiry (100 ms)

When traffic ends (e.g., iperf3 finishes its UDP flood), the counter-based staleness
mechanisms don't help because very few packets arrive. The time-based expiry handles this:

```c
struct timespec now;
clock_gettime(CLOCK_MONOTONIC, &now);
int64_t elapsed_ns = (now.tv_sec - ce->last_ddds_time.tv_sec) * 1e9
                   + (now.tv_nsec - ce->last_ddds_time.tv_nsec);
if (elapsed_ns > ED_CU_DDDS_EXPIRY_NS) {  // 100 ms
    break;  // Bypass all early-drop logic, let packet through
}
```

**Why 100 ms:** After the UDP flood ends, the DU's RLC drains in microseconds (the radio
continues transmitting buffered data). But the CU still holds the last DDDS (which
reported a mostly-full buffer). iperf3's TCP control exchange (SYN, final results)
arrives seconds later. Without the timer, these ~10 TCP retransmits all get hard-dropped
(they never reach the staleness escape threshold of 100). With the 100 ms timer, the
DDDS expires before the first TCP retransmit (TCP's minimum RTO is 200 ms on Linux),
so the retransmit passes through.

**Performance note:** `clock_gettime(CLOCK_MONOTONIC)` on Linux is served via vDSO (virtual
dynamic shared object) — it reads from a shared memory page in userspace, not a real
system call. Cost is ~20-30 ns per call, completely negligible at 14,500 packets/sec.

### 7.5 Complete CU Path Flow

```
Enter nr_pdcp_data_req_drb()
  │
  ├─ raw_ddds = gtpv1u_get_ddds_info(...)  →  -1?  → PASS (no DDDS yet)
  │
  ├─ Update cache entry (seq tracking, timestamp)
  │
  ├─ Check DDDS expiry: elapsed > 100 ms?  → PASS (DDDS expired)
  │
  ├─ available = raw_ddds
  │
  ├─ total_since_seq_change >= 500 (STALE_HARD)?  → Force available = 0
  │
   ├─ available < 5 MB (ED_CU_DROP_THRESHOLD)?
  │   ├─ drops_since_seq_change >= 100 (STALE_ESCAPE)?  → PASS (probe)
   │   └─ Otherwise → DROP
   │
   └─ Otherwise → PASS
  │
  ▼
Passed: rb->process_sdu() assigns SN, then deliver to GTP-U
```

---

## 8. GTP-U Changes: DDDS Infrastructure

### 8.1 New Bearer Fields (`gtp_itf.cpp`)

Two fields added to `gtpv1u_bearer_t`:

```c
typedef struct gtpv1u_bearer_s {
  // ... existing fields ...
  int32_t ddds_desired_buffer_size;  // -1 = no report yet
  uint32_t ddds_update_seq;          // Monotonic counter, incremented on each DDDS
} gtpv1u_bearer_t;
```

Initialized in `newGtpuCreateTunnel()`:

```c
gtpv1u_bearer_t bearer = {
    // ...
    .ddds_desired_buffer_size = -1,
    .ddds_update_seq = 0,
};
```

### 8.2 DDDS Generation (DU Side)

In `Gtpv1uHandleGpdu()`, after delivering the DL packet to RLC, the DU checks:

```c
if (NR_PDCP_PDU_SN > 0 && NR_PDCP_PDU_SN % 5 == 0) {
    int rlc_tx_buffer_space = nr_rlc_get_available_tx_space(ue_id, rb_id + 3);
    fillDlDeliveryStatusReport(&ext, rlc_tx_buffer_space, NR_PDCP_PDU_SN);
    // Send DDDS back to CU via GTP-U
}
```

`NR_PDCP_PDU_SN` is the NR-U Sequence Number from the DL User Data extension header.
Every 5th packet triggers a DDDS with the current RLC buffer availability.

### 8.3 NR-U Sequence Number Fix

**Bug found and fixed:** The original code read the NR-U SN from the wrong offset in the
GTP-U extension header. It read from `additional_offset` (= 6), which pointed to
padding/next-ext-type/first-PDCP-PDU-byte — producing a value that only triggered the
`% 5 == 0` check ~25% of the time.

**Fix:** Read from `offset + 3..+5`, which is the actual NR-U SN field per TS 38.425
Figure 5.5.2.1-1:

```c
// Fixed: read from the mandatory NR-U SN field
NR_PDCP_PDU_SN = (uint32_t)msgBuf[offset + 3] << 16
               | (uint32_t)msgBuf[offset + 4] << 8
               | (uint32_t)msgBuf[offset + 5];
```

### 8.4 DDDS Reception (CU Side)

When the CU receives a GTP-U packet with a NR-RAN Container of PDU type 1 (DL Data
Delivery Status), it parses `desired_buffer_size` and stores it:

```c
} else if (PDU_type == 1) {  // DL Data Delivery Status
    uint32_t desired_buffer_size = (msgBuf[offset+3] << 24)
                                 | (msgBuf[offset+4] << 16)
                                 | (msgBuf[offset+5] << 8)
                                 |  msgBuf[offset+6];
    // Store in bearer struct under gtp_lock:
    bIt->second.ddds_desired_buffer_size = (int32_t)desired_buffer_size;
    bIt->second.ddds_update_seq++;
}
```

### 8.5 DDDS Query API

A new thread-safe function allows PDCP to query the latest DDDS:

```c
// Declared in gtp_itf.h:
int gtpv1u_get_ddds_info(instance_t instance, ue_id_t ue_id, int bearer_id, uint32_t *out_seq);

// Returns: desired_buffer_size (bytes available in DU's RLC), or -1 if none received
// out_seq: monotonic counter incremented on each DDDS reception
```

This acquires `globGtp.gtp_lock` once, looks up the bearer, and returns both values.

### 8.6 DL User Data: report_delivered Flag

When the CU sends a DL packet to the DU via `gtpv1uSendDirectWithNRUSeqNum()`, the DL User
Data extension header includes `report_delivered = true`. This tells the DU "I want DDDS
reports back." The DU uses this flag plus the `% 5 == 0` check to decide when to generate
DDDS.

---

## 9. Tunable Parameters

All parameters are `#define` constants. They can be adjusted without modifying logic.

### 9.1 Parameter Reference

#### Monolithic / DU-colocated path

| Parameter             | Default | Location             | Purpose                                                                          |
| --------------------- | ------- | -------------------- | -------------------------------------------------------------------------------- |
| `ED_MONO_DROP_MARGIN` | 5 KB    | nr_pdcp_oai_api.c    | Thread-race safety margin added on top of the SDU size                           |
| `RLC_TX_MAXSIZE`      | 10 MB   | platform_constants.h | Constructor input; AM entities multiply by 5 → **50 MB effective** per AM bearer |

#### CU / F1-split path

| Parameter              | Default     | Location          | Purpose                                                        |
| ---------------------- | ----------- | ----------------- | -------------------------------------------------------------- |
| `ED_CU_DROP_THRESHOLD` | 5 MB        | nr_pdcp_oai_api.c | Buffer level below which CU drops SDUs pre-SN (see formula)    |
| `ED_CU_STALE_ESCAPE`   | 100 drops   | nr_pdcp_oai_api.c | Consecutive drops before a probe packet passes through         |
| `ED_CU_STALE_HARD`     | 500 packets | nr_pdcp_oai_api.c | Packets without DDDS update before forcing hard-drop override  |
| `ED_CU_DDDS_EXPIRY_NS` | 100 ms      | nr_pdcp_oai_api.c | Inactivity window after which DDDS is considered expired       |
| `ED_CACHE_SLOTS`       | 32          | nr_pdcp_oai_api.c | LCID-cache slots (must be power of 2)                          |
| `DDDS_REPORT_PERIOD`   | 5 packets   | gtp_itf.cpp       | DU sends one DDDS every N DL data packets; see §9.2 for tuning |

### 9.2 DDDS Frequency Optimization Model

The DDDS report period $N$ controls two competing costs:

**1. Buffer staleness (drives threshold up):** The CU's view of the DU buffer is at most
$\tau$ seconds old:
$$\tau(N) = D_{F1} + \frac{N \cdot p}{R}$$
During that window the buffer fills at the excess rate, giving the minimum safe threshold:
$$T_{\min}(N) = (R - C) \cdot \tau(N)$$

**2. Control-plane overhead (drives N up):** Each DDDS report is a GTP-U packet of ~$S$
bytes ($S \approx 70$ B). As a fraction of air capacity:
$$\eta(N) = \frac{R \cdot S}{N \cdot p \cdot C}$$

**Cost function** (minimise both simultaneously, equal weights):
$$\text{Cost}(N) = \frac{T_{\min}(N)}{B} + \eta(N)$$

Setting $\partial\,\text{Cost}/\partial N = 0$ gives the optimal period:
$$\boxed{N^* = \sqrt{\frac{R^2 \cdot S \cdot B}{p^2 \cdot C \cdot (R - C)}}}$$

**Numerical example** (R = 200 Mbps, C = 118 Mbps, S = 70 B, B = 10 MB, p = 1 400 B):
$$N^* = \sqrt{\frac{(25 \times 10^6)^2 \times 70 \times 10^7}{1400^2 \times 14.75 \times 10^6 \times 10.25 \times 10^6}} \approx 38$$

However, the optimum is **flat** near $N^*$: the cost difference between $N = 10$ and
$N = 50$ is less than 5%. More importantly, when $D_{F1} \gg N \cdot p / R$ (typical
for $D_{F1} \geq 1\,\text{ms}$, $N \leq 100$), the F1 delay dominates $\tau$ and
increasing $N$ does **not meaningfully change** the required threshold. In that
regime the overhead savings from higher $N$ are free.

**Crossover point** (where DDDS interval equals F1 delay):
$$N_{co} = \frac{D_{F1} \cdot R}{p}$$

| $D_{F1}$ | $N_{co}$ @ 200 Mbps / 1 400 B |
| -------- | ----------------------------- |
| 1 ms     | 18 packets                    |
| 5 ms     | 89 packets                    |
| 20 ms    | 357 packets                   |

**Recommendation:**

- For $N \leq N_{co}$, reducing $N$ buys fresher info but adds overhead.
- For $N > N_{co}$, $N$ barely affects the threshold but saves overhead → prefer high $N$.
- Safe starting point: set $N = \lceil N_{co} / 2 \rceil$ as a balanced choice.

**Potential improvements:**

1. **Adaptive DDDS:** Increase rate when `ddds_desired_buffer_size` is within 2×$T_{\min}$ of threshold; revert when healthy. This gives burst responsiveness without steady-state overhead.
2. **Event-driven DDDS:** Trigger an immediate DDDS whenever the DU's buffer level crosses a configurable fence (e.g., moves by more than 20% of $B$), in addition to the periodic report.
3. **CU-side extrapolation:** Between DDDS reports, the CU can extrapolate the buffer level as $\hat{b}(t) = b_0 - (R - C) \cdot (t - t_0)$ and substitute $\hat{b}$ for `raw_ddds`. This removes the need for a large threshold margin at the cost of requiring an accurate $R$ and $C$ estimate.

### 9.3 Tuning Guidelines

- **`ED_MONO_DROP_MARGIN`:** Scale with sender bitrate.
  $\text{margin} \geq t_\text{quantum} \times R / 8$ bytes (scheduler quantum ≈ 1–4 ms).
  50 KB is appropriate for up to ~100 Mbps; raise to 256 KB above 1 Gbps; 5–10 KB is
  sufficient below 10 Mbps.

- **`ED_CU_DROP_THRESHOLD`:** Start from $T_{\min}$ (formula above) and add a 2–5×
  safety factor. For a 5 ms F1 / 200 Mbps scenario $T_{\min} \approx 54$ KB; a 5×
  factor gives **270 KB**. For Kubernetes ($D_{F1} \approx 20$ ms): $T_{\min} \approx
  205$ KB → target **512 KB – 1 MB**. The current default of 5 MB is safe but causes
  unnecessarily high queuing when the buffer is between $T_{\min}$ and 5 MB.

- **`DDDS_REPORT_PERIOD`:** Use $N^*$ from the formula, or the crossover heuristic above.
  Current default of 5 is intentionally conservative; $N = 30$–50 reduces overhead by
  6–10× with the same threshold at typical F1 delays.

- **`ED_CU_STALE_ESCAPE`:** Must be ≫ $N$ (so it never misconstrues a healthy DDDS gap
  as staleness). 100 drops ≈ 140 KB burst — safe at any threshold above 200 KB.

- **`ED_CU_DDDS_EXPIRY_NS`:** Must be < TCP minimum RTO (~200 ms on Linux). 100 ms
  is correct; do not raise above 150 ms.

---

## 10. How to Test

### 10.1 Build

No special build flags are required. The early-drop code is compiled into both monolithic
and split builds automatically:

```bash
# Monolithic gNB:
cd cmake_targets
./build_oai --gNB -w USRP

# CU/DU split:
./build_oai --gNB -w USRP   # for DU (includes RLC + GTP-U changes)
./build_oai --gNB -w USRP   # for CU (includes PDCP + GTP-U changes)
```

### 10.2 Test Scenario: UDP Flood

Start a high-rate UDP downlink flood to trigger the early-drop mechanism:

```bash
# On the UE side:
iperf3 -s

# On the server side (connected to UPF):
iperf3 -c <UE_IP> -u -b 200M -t 30 -l 1400
```

**Expected behavior:**

- Throughput stabilizes at air-rate (~118 Mbps for 106 PRB / 30 kHz)
- Log shows `[EARLY DROP]` messages when DDDS goes below threshold
- No UE-side SN-gap/reordering stalls caused by post-SN RLC rejects

### 10.3 Test Scenario: iperf3 Completion (CU/DU Split)

This tests the DDDS expiry timer:

```bash
# Short UDP flood followed by TCP result exchange:
iperf3 -c <UE_IP> -u -b 200M -t 10
```

**Expected behavior:**

- iperf3 completes cleanly (no hang)
- After UDP flood ends, log shows `[EARLY DROP] CU: DDDS expired (age=XXX ms), bypassing drop`
- TCP control exchange completes after ~200 ms delay (one TCP retransmit)

### 10.4 What to Look For in Logs

Enable PDCP info-level logging to see early-drop activity:

```
# During active traffic (every 5000th packet):
[EARLY DROP] CU: raw_ddds=14680064 threshold=5242880 seq=1234 drops_since_seq=0 total_stale=3 age_ms=0

# After traffic ends and DDDS expires:
[EARLY DROP] CU: DDDS expired (age=150 ms), bypassing drop
```

---

## 11. Log Messages Reference

| Log Message                                                    | Level        | Meaning                                                                                                     |
| -------------------------------------------------------------- | ------------ | ----------------------------------------------------------------------------------------------------------- |
| `[EARLY DROP] CU: raw_ddds=... threshold=...`                  | INFO         | Periodic status dump (every 5000 packets). Shows current DDDS, threshold, staleness counters, and DDDS age. |
| `[EARLY DROP] CU: DDDS expired (age=... ms), bypassing drop`   | INFO         | DDDS timer expired. All packets pass through until new DDDS arrives.                                        |
| `DDDS received: desired_buffer_size=... for UE ... bearer ...` | DEBUG (GTPU) | DU→CU: a DDDS was received and stored.                                                                      |
| `NR_PDCP_PDU_SN (NR-U SN): ...`                                | DEBUG (GTPU) | DL User Data: NR-U SN parsed from extension header.                                                         |
| `Create and send DL DATA Delivery status...`                   | DEBUG (GTPU) | DU is generating a DDDS to send to CU.                                                                      |
| `Available buffer size in RLC for Tx: ...`                     | DEBUG (GTPU) | RLC buffer space queried for DDDS report.                                                                   |

---

## 12. FAQ / Design Decisions

### Why are the monolithic and CU thresholds fundamentally different?

The monolithic margin (`ED_MONO_DROP_MARGIN`, 50 KB) covers only a **thread-scheduling
race**: the gap between `nr_rlc_get_available_tx_space()` and the actual `deliver_pdu`
call is nanoseconds to microseconds — there is no network path. The RLC view is
always fresh.

The CU threshold (`ED_CU_DROP_THRESHOLD`) must cover **DDDS staleness**: the CU's last
known buffer level may be up to $\tau = D_{F1} + N \cdot p / R$ seconds old. During
that window the buffer can fill at rate $(R - C)$. The required threshold therefore
scales with _F1 delay × excess rate_, not with thread scheduling.

|                     | Monolithic                           | CU/F1-split                       |
| ------------------- | ------------------------------------ | --------------------------------- |
| Buffer info source  | Direct function call (shared memory) | DDDS over F1/GTP-U (stale)        |
| Worst-case info age | < 1 µs (thread switch)               | $D_{F1}$ + inter-DDDS gap         |
| Threshold nature    | SDU size + small thread-race slack   | Delay × excess-rate (KB–MB range) |
| Current default     | 50 KB margin                         | 5 MB (over-conservative)          |
| Typical optimal     | 10–100 KB                            | 54 KB–512 KB (see §9.2 formula)   |

### Why is 5 MB the current CU default if the formula gives ~54 KB?

5 MB was chosen before the model was written down, to guarantee zero RLC rejects
during initial integration on Kubernetes (where F1 delay can be 20–50 ms and the
excess rate at 200 Mbps sender / 118 Mbps air is ~82 Mbps ≈ 10 MB/s). Even at
50 ms: $T_{\min} = 10.25 \times 10^6 \times 0.050 = 512\,\text{KB}$. 5 MB is still
~10× oversized, but it is safe across all environments. Now that the formula is
available, the recommended path is to lower the threshold and keep a 2–5× safety
factor.

### Why can the monolithic margin be as small as 5 KB?

At 10 Mbps sender rate the thread-race volume is
$4\,\text{ms} \times 10 \times 10^6 / 8 = 5\,\text{KB}$. 5 KB is therefore the
correct floor at that bitrate. At 200 Mbps the same formula gives 100 KB, so the
50 KB default is tight but not excessively wasteful (the RLC buffer is 50 MB for AM).

### Why not use event-driven DDDS instead of periodic?

Event-driven DDDS (send on buffer-level change) would minimise both overhead and
latency simultaneously. It requires the DU to run a background task comparing the
current RLC level against the last reported level, adding CPU and complexity. The
periodic approach is simpler and well-studied. Adaptive rate (§9.2 improvement 1)
gives most of the benefit at lower implementation cost.

### Why keep `ED_CU_STALE_ESCAPE` at 100 if the threshold is lowered?

If `ED_CU_DROP_THRESHOLD` is lowered to, say, 256 KB, the escape burst (100 drops ×
1 400 B = 140 KB) still fits safely below the threshold. The value is safe to keep
at 100. If the threshold is lowered below ~150 KB, reduce `ED_CU_STALE_ESCAPE`
proportionally: $\text{ESCAPE} \leq \lfloor T / (2 \cdot p) \rfloor$.
