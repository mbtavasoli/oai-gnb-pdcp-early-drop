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

**RLC TX Buffer:** Configured with `RLC_TX_MAXSIZE = 10,000,000` bytes (10 MB) per bearer
per UE. In practice, with 5 RLC entities active, total capacity is ~50 MB. The RLC entity
rejects a new SDU if `current_tx_size + sdu_size > tx_maxsize`.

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

### 3.1 Why Simple Threshold Dropping Fails

A naive approach — "drop if buffer < X" — causes oscillation:

1. Buffer is above threshold → all packets pass → buffer fills rapidly (sender >> air rate)
2. Buffer drops below threshold → all packets dropped → buffer drains (air rate empties it)
3. Buffer goes above threshold again → cycle repeats

This ON/OFF oscillation creates **bursts**: during the "pass" phase, many SDUs enter the
pipeline simultaneously. Some arrive at RLC just as it fills up → rejected after SN
assignment → SN gaps → UE stall.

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
in the RLC TX buffer), and drop the SDU if there isn't enough room (with a 50 KB safety
margin for queue processing lag).

### 4.2 CU/DU F1 Split Mode

A sophisticated multi-layer approach:

1. **DDDS collection:** The DU reports RLC buffer availability via DDDS, stored in the
   GTP-U bearer context.

2. **Two-tier dropping:** A proportional drop zone (20 MB → 5 MB) plus a hard cutoff (< 5 MB)
   prevents the oscillation problem.

3. **Staleness escape:** After 100 consecutive drops without a new DDDS, one SDU is let
   through to trigger a fresh DDDS from the DU ("probe packet").

4. **Stale hard-drop:** After 500 packets without a DDDS update, proportional dropping is
   replaced with hard-drop + escape, since the proportional data is too old to trust.

5. **Time-based DDDS expiry (100 ms):** After 100 ms with no DDDS update, ALL packets are
   let through (DDDS is considered invalid). This handles end-of-traffic scenarios where
   iperf3's TCP control packets would otherwise be permanently blocked.

### 4.3 Visual Summary

```
Available     │
Buffer Space  │
(RLC TX)      │
              │
50 MB ────────┤  ← RLC buffer capacity (RLC_TX_MAXSIZE * num_entities)
              │  All packets pass (no dropping)
              │
              │
20 MB ────────┤  ← ED_CU_DROP_START: proportional zone begins
              │  Drop probability increases linearly:
              │    0% at 20 MB → 100% at 5 MB
              │  Equilibrium: sender rate matches air rate
              │  System stabilizes around ~14 MB free
              │
 5 MB ────────┤  ← ED_CU_DROP_HARD: 100% drop (safety valve)
              │  Except: every 100th drop, one "probe" passes
              │  (staleness escape)
 0 MB ────────┤  ← RLC buffer completely full
```

---

## 5. Modified Files Summary

Only **two source files** and **one header file** are modified:

| File                                        | Purpose               | Changes                                                                    |
| ------------------------------------------- | --------------------- | -------------------------------------------------------------------------- |
| `openair2/LAYER2/nr_pdcp/nr_pdcp_oai_api.c` | PDCP API (main logic) | Early-drop logic in `nr_pdcp_data_req_drb()`, LCID cache, defines          |
| `openair3/ocp-gtpu/gtp_itf.cpp`             | GTP-U tunneling       | DDDS parsing/storage, NR-U SN fix, `gtpv1u_get_ddds_info()`, bearer fields |
| `openair3/ocp-gtpu/gtp_itf.h`               | GTP-U header          | Declaration of `gtpv1u_get_ddds_info()`                                    |

---

## 6. Monolithic / DU-Colocated Path (Detailed)

### 6.1 Where the Code Lives

All early-drop logic lives in the function `nr_pdcp_data_req_drb()` in
`openair2/LAYER2/nr_pdcp/nr_pdcp_oai_api.c`. This function is called for every downlink DRB
(Data Radio Bearer) SDU — i.e., every IP packet going to a UE.

### 6.2 The LCID Cache

Before querying RLC, we need to know the **Logical Channel ID (LCID)** corresponding to
the DRB. OAI's PDCP uses `(ue_id, drb_id)` identifiers while RLC uses `(rlc_ue_id, lcid)`.
The mapping requires a scan (`nr_rlc_get_lcid_from_rb()`), which is too expensive to do
per-packet.

**Solution:** A direct-mapped cache with 32 slots, indexed by `(ue_id XOR drb_id) & 31`.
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
if (available < (int)sdu_buffer_size + (50 * 1024))
    return 1;  // Drop: not enough room + 50 KB margin
```

The 50 KB margin accounts for processing lag — between checking and the SDU actually
entering RLC, a few more SDUs may have arrived from the RLC queue thread.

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

### 7.2 Two-Tier Drop Logic

Unlike the monolithic path (simple threshold), the CU path uses a two-tier system to
avoid the oscillation described in Section 3.1.

#### Proportional Zone (20 MB to 5 MB)

When available buffer is between `ED_CU_DROP_START` (20 MB) and `ED_CU_DROP_HARD` (5 MB),
packets are dropped with linearly increasing probability:

```
Drop probability = 1 - (available - ED_CU_DROP_HARD) / (ED_CU_DROP_START - ED_CU_DROP_HARD)
```

At 20 MB free: 0% drops. At 5 MB free: 100% drops. At 12.5 MB: 50% drops.

The implementation uses a deterministic counter (not random) for reproducibility:

```c
static uint32_t ed_cu_ctr = 0;
ed_cu_ctr++;
int range = ED_CU_DROP_START - ED_CU_DROP_HARD;  // 15 MB
int pass_frac = (int)((int64_t)(available - ED_CU_DROP_HARD) * 256 / range);
if ((int)(ed_cu_ctr & 0xFF) >= pass_frac) {
    return 1;  // Drop
}
```

`pass_frac` ranges from 0 (at ED_CU_DROP_HARD) to 256 (at ED_CU_DROP_START). The counter
cycles through 0..255, and the packet passes only if `counter < pass_frac`.

**Why this works:** At equilibrium, the system finds a stable operating point where
`CU_sending_rate ≈ air_rate`. With a 200 Mbps sender and 118 Mbps air rate, the equilibrium
settles at ~14 MB free (36 MB used), dropping ~41% of packets, sending ~118 Mbps = air rate.
No oscillation.

#### Hard Cutoff (< 5 MB)

Below `ED_CU_DROP_HARD`, all packets are dropped (100% drop rate). This is a safety valve
for the rare case where in-flight SDUs (already past the proportional check) overshoot.
The 5 MB margin is much larger than worst-case in-flight data (kernel + GTP-U pipeline).

### 7.3 Staleness Detection and Escape

DDDS reports can become stale. The system tracks this with two counters per cache entry:

- **`drops_since_seq_change`:** Incremented on each drop. Reset when a new DDDS arrives
  (i.e., `ddds_seq` changes). When this reaches `ED_CU_STALE_ESCAPE` (100), one packet
  is let through as a "probe."

- **`total_since_seq_change`:** Counts all packets (not just drops) since the last DDDS
  update. When this reaches `ED_CU_STALE_HARD` (500), the system treats the buffer as
  full (hard-drop only + escape probes).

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
  ├─ available >= 20 MB (ED_CU_DROP_START)?  → PASS (plenty of room)
  │
  ├─ total_since_seq_change >= 500 (STALE_HARD)?  → Force available = 0
  │
  ├─ available < 5 MB (ED_CU_DROP_HARD)?
  │   ├─ drops_since_seq_change >= 100 (STALE_ESCAPE)?  → PASS (probe)
  │   └─ Otherwise → DROP (hard cutoff)
  │
  └─ Proportional zone (5 MB to 20 MB):
      ├─ counter mod 256 >= pass_frac?  → DROP
      │   ├─ drops_since_seq_change >= 100?  → PASS (probe)
      │   └─ Otherwise → DROP (proportional)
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

All parameters are `#define` constants in `nr_pdcp_oai_api.c`. They can be adjusted
without modifying logic:

| Parameter              | Value                | Location             | Purpose                                              |
| ---------------------- | -------------------- | -------------------- | ---------------------------------------------------- |
| `ED_CU_DROP_START`     | 20 MB (20×1024×1024) | nr_pdcp_oai_api.c    | Buffer level where proportional dropping begins      |
| `ED_CU_DROP_HARD`      | 5 MB (5×1024×1024)   | nr_pdcp_oai_api.c    | Buffer level where 100% dropping begins              |
| `ED_CU_STALE_ESCAPE`   | 100                  | nr_pdcp_oai_api.c    | Consecutive drops before a probe packet passes       |
| `ED_CU_STALE_HARD`     | 500                  | nr_pdcp_oai_api.c    | Packets without DDDS update before forcing hard-drop |
| `ED_CU_DDDS_EXPIRY_NS` | 100 ms (100×10⁶)     | nr_pdcp_oai_api.c    | Time without DDDS update before bypassing drop logic |
| `ED_CACHE_SLOTS`       | 32                   | nr_pdcp_oai_api.c    | Number of LCID cache slots (must be power of 2)      |
| DDDS frequency         | every 5th packet     | gtp_itf.cpp          | `NR_PDCP_PDU_SN % 5 == 0`                            |
| Monolithic margin      | 50 KB                | nr_pdcp_oai_api.c    | Safety headroom for RLC queue lag                    |
| `RLC_TX_MAXSIZE`       | 10,000,000           | platform_constants.h | Max RLC TX buffer per entity (unchanged)             |

### Guidelines for Tuning

- **ED_CU_DROP_START:** Should be ~30-50% of total RLC capacity. Too low → proportional zone
  too narrow, behaves like binary threshold. Too high → unnecessary drops at low load.

- **ED_CU_DROP_HARD:** Should be large enough to absorb in-flight SDUs between consecutive
  DDDS reports. With DDDS every 5 packets at 1400 B each, that's ~7 KB in flight, plus
  kernel/GTP-U pipeline. 5 MB is very conservative.

- **ED_CU_STALE_ESCAPE:** Should be well above normal DDDS inter-arrival (5 packets) but
  low enough to react quickly. 100 drops ≈ 140 KB — probing costs are negligible.

- **ED_CU_DDDS_EXPIRY_NS:** Must be shorter than TCP's minimum RTO (200 ms on Linux) so
  TCP retransmits pass through after traffic stops. 100 ms is a good default.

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
- Log shows `[EARLY DROP]` messages with proportional dropping
- Drop rate converges to ~(1 - air_rate/sender_rate) ≈ 41%
- No throughput oscillations or stalls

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
[EARLY DROP] CU: raw_ddds=14680064 start=20971520 hard=5242880 seq=1234 drops_since_seq=0 total_stale=3 age_ms=0

# After traffic ends and DDDS expires:
[EARLY DROP] CU: DDDS expired (age=150 ms), bypassing drop
```

---

## 11. Log Messages Reference

| Log Message                                                    | Level        | Meaning                                                                                                      |
| -------------------------------------------------------------- | ------------ | ------------------------------------------------------------------------------------------------------------ |
| `[EARLY DROP] CU: raw_ddds=... start=... hard=...`             | INFO         | Periodic status dump (every 5000 packets). Shows current DDDS, thresholds, staleness counters, and DDDS age. |
| `[EARLY DROP] CU: DDDS expired (age=... ms), bypassing drop`   | INFO         | DDDS timer expired. All packets pass through until new DDDS arrives.                                         |
| `DDDS received: desired_buffer_size=... for UE ... bearer ...` | DEBUG (GTPU) | DU→CU: a DDDS was received and stored.                                                                       |
| `NR_PDCP_PDU_SN (NR-U SN): ...`                                | DEBUG (GTPU) | DL User Data: NR-U SN parsed from extension header.                                                          |
| `Create and send DL DATA Delivery status...`                   | DEBUG (GTPU) | DU is generating a DDDS to send to CU.                                                                       |
| `Available buffer size in RLC for Tx: ...`                     | DEBUG (GTPU) | RLC buffer space queried for DDDS report.                                                                    |

---
