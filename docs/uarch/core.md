# Core

A core runs one block at a time, with up to `W` warps (default 8). This document covers its
structure (§1–10) and its exact timing (§11). The timing model in `rust/mgpu-core/src/timing.rs`
implements §11, and the RTL is compared against it.

`P = 32/L` is the number of passes a vector instruction takes (4 for the default `L = 8`).

## 1. Pipeline overview

```
 fetch (F) -> decode (D) -> instruction buffer (per warp)
                                   |
 schedule (S) -> operand read (R) -> execute (X: unit-specific, P passes) -> writeback (W)
```

- **Instruction buffer.** Each warp has a one-entry *instruction buffer*: its next instruction,
  fetched and decoded ahead of time.
- **Scheduling.** The scheduler issues at most one instruction per cycle, from a warp whose buffer is
  full, that has no instruction in flight, and whose execution unit will be free when the instruction
  gets there.
- **No hazard logic.** Because a warp never has two instructions in flight, there is no forwarding,
  scoreboarding or hazard detection.

## 2. Warp table (in `mgpu_core`)

### 2.1 Per-slot state

| Field | Width | Meaning |
|---|---|---|
| `live` | 1 | The slot holds a warp of the current block |
| `pc` | 32 | PC of the next instruction to issue |
| `ibuf_valid`, `ibuf_word`, `ibuf_ctrl`, `ibuf_ff` | 1, 32, `ctrl_t`, 1 | The instruction buffer and its fetch-fault marker (held in `mgpu_fetch`) |
| `fetch_pend` | 1 | The warp's next instruction has yet to be requested |
| `in_flight` | 1 | An instruction of this warp is between S and W |
| `wait_bar` | 1 | BAR completed, waiting for release (arrived once `stores_out = 0`) |
| `wait_fence` | 1 | FENCE completed, waiting for outstanding stores |
| `stores_out` | 6 | Outstanding global store segments (acknowledged by memory) |
| `exited` | 1 | Executed EXIT |

### 2.2 Block start

The core takes `start` when it is idle or in its `block_done` cycle. In that one cycle:
- slots `0 … NUM_WARPS−1` get `live = 1` and `pc = ENTRY`, with every flag cleared;
- the scalar register file is loaded: s1–s8 from ARG0–7, s31 = the launch EXEC ([HOST] §13.3), and
  every other register 0;
- the vector register file's valid bits are cleared, so v1–v31 read 0 (§6);
- the shared memory's valid bits are cleared, so every word reads as the poison value.

Fetch then starts one warp per cycle: warp *w* may make its first request *w* + 1 cycles after the
start cycle (§11.1).

The block is done when every live slot has `exited = 1` and the core has no outstanding memory
requests. Then `block_done` pulses and the core returns to idle.

## 3. Scheduler (in `mgpu_core`)

A warp is **ready** if all of these hold:
- `live`
- `ibuf_valid`
- not `in_flight` or `exited`
- not `wait_bar`, unless the barrier releases in this cycle
- not `wait_fence` with `stores_out ≠ 0`

No warp is ready once the core has stopped issuing because of a fault (§5).

Its instruction is **issuable** if, for a global memory instruction, the memory arbiter has room
(§11.2), and if the execution unit it needs will accept it at the start of
execute (§11.2).

The scheduler grants the first issuable warp in round-robin order, starting from the slot after the
one granted last. It grants at most one warp per cycle. Fetch requests are arbitrated round-robin in the same way, with their own pointer (`mgpu_fetch`).

## 4. Fetch and I-cache (`mgpu_fetch`)

The I-cache is 2 KiB, direct-mapped, with 16 lines of 128 bytes (one memory segment):
- **Tag:** the whole line address, bits [31:7]; **index:** bits [10:7]; **word:** bits [6:2].
- **Hit:** the word is available one cycle after the request (F). Decode takes one more cycle (D),
  then the instruction buffer is valid.
- **Miss:** the line is read through the I-fetch memory port. The entry immediately takes the new
  tag and becomes *pending*. Requests that hit a pending line wait for its fill. Each fill is tagged
  with the slot of the warp that missed (that warp cannot fetch again before its word arrives, so the
  tag is unique). Fills may overlap; the memory serializes them (§11.4).
- **Fill response:** the word goes to every warp waiting for that fill. The line is installed only if
  the entry is still pending for that same fill; a later miss to the same index may have replaced it.
- **Invalidation:** every line is invalidated at launch. Code must not change during a kernel
  ([MEM-2]), so no other coherence is needed.

**When the next instruction is fetched:**
- For a *sequential* instruction (anything except S_BZ, S_BNZ, S_J and EXIT), fetch of PC + 4
  starts in the cycle after issue. It is a prefetch that overlaps execution.
- For a branch, the fetch starts in the writeback cycle, once the target is known. The buffer is
  then valid one cycle after the warp could otherwise issue, so a branch costs one extra cycle per
  warp. There is no misprediction penalty, because there is no prediction.

A fetch from a PC beyond `MEM_SIZE − 4` does not touch the cache. It turns the buffer entry into a
fetch-fault marker, which faults when the warp is next scheduled ([MEM-7]).

## 5. Decode (`mgpu_decode`)

`mgpu_decode` is combinational. It uses `decode_op` from `mgpu_isa_pkg`, which is generated from
`spec/isa.toml`, and `mgpu_fetch` instantiates one per warp. It produces `ctrl_t`
(`mgpu_core_pkg`):

| Field | Meaning |
|---|---|
| `illegal` | [DEC-1], or [DEC-3] for GETSR |
| `op` | Operation |
| `unit` | SALU, VALU, FPU, SFU or LSU |
| `rd`, `ra`, `rb`, `rc` | Register numbers |
| `sb` | rb is a broadcast scalar |
| `b_imm`, `imm` | Operand B is the immediate; the extended immediate, shift amount or branch offset |
| `vec_dst`, `scl_dst` | Writes a vector or a scalar register |
| `branch` | S_BZ, S_BNZ or S_J |
| `mem_shared` | The access targets shared memory |

An illegal instruction is carried as a fault marker and faults when issued (code 1, info = word).

Faults are detected at issue (illegal words, fetch-fault markers, barrier mismatches), except LSU
address faults, which the LSU detects with its address analysis at *t* + 1 + *P* (§8.1). The core
then stops issuing, lets every other instruction in flight complete, and reports the fault record
once the dispatcher allows it (top.md §6).
- The reported fault is the one whose instruction issued first, and `CYCLES` follows §11.6 (its
  issue cycle + 1), exactly as in the timing model.
- Instructions issued between an LSU fault's issue and its detection still complete. The ISA allows
  this: memory after a fault is undefined ([FLT-1]).

## 6. Register files (`mgpu_srf`, `mgpu_vrf`)

**Scalar register file (`mgpu_srf`):** W × 32 × 32 bits (1 KiB at W = 8), in flip-flops.
- Five combinational read ports (ra, rb, rc, rd and s31), read in the issue cycle. s31 is EXEC
  ([EX-3]).
- Three write ports: the SALU, the VALU (V_CMP, V_READLANE) and the LSU (S_LW).
- s0 reads as 0. Block start loads every register in one cycle (§2.2).

**Vector register file (`mgpu_vrf`):**
- **One bank per warp slot.** A warp has at most one instruction in flight, so at most one unit
  writes a given warp in a cycle. Each bank has a single write port, muxed among six writers (VALU,
  FPU, SFU and three LSU paths).
- **Read copies.** Each bank has four identical copies, one per operand stream: va, vb, vc and the
  old vd. Every write goes to all four. The first three give the three source reads of
  FFMA/IMAD/SEL. The vd copy supplies the data of vector stores (V_SW, V_STS) and the old lane values
  for the retire records.
- **Pass RAMs.** Inside each copy, one RAM (`mgpu_ram`, registered read) per pass: 32 registers ×
  `L` × 32 bits, with a write enable per lane. A pass of an instruction reads one RAM; a
  full-register write (a load, V_SHFL) writes all of them in the same cycle. At the defaults this is
  8 banks × 4 copies × 4 passes = 128 RAMs of 32 × 256 bits, 128 KiB in total (32 KiB per copy).
- **Block start.** RAMs cannot be cleared in one cycle, so a valid bit per (warp, register, lane) is
  cleared instead, and a lane that was never written reads 0 (ISA §13.3).
- v0 is never written, so it reads as 0.

**Operand read.** After an instruction issues at *t*, its warp's sequencer reads pass *p* of each
source register in cycle *t* + 1 + *p*; the data arrives in *t* + 2 + *p*, as pass *p* enters the
unit (§11.2).
- A unit narrower than a slice (the SFU, `S` < `L`) keeps the slices it has received and takes its
  lanes from them.
- **Write-back.** The VALU, FPU and SFU write each pass back as it leaves the unit, with the pass's
  EXEC bits as lane enables ([EX-3]); the LSU writes whole registers under EXEC.

## 7. Execution units

| Unit | Executes | Lanes | Occupancy (cycles busy) | Latency (cycles to result) |
|---|---|---|---|---|
| SALU | S_ALU, immediates, S_GETSR, branches, NOP, FENCE, EXIT, BAR, scalar compares | 1 | 1 | 1 |
| VALU | V_ALU, V_ADDI/ANDI, V_CMP (int and float), V_R4 IMAD/SEL, V_GETSR | `L` | `P` | 2 |
| VALU (cross-lane) | V_READLANE, V_SHFL | `L` | `2P` | 2 |
| FPU | FADD, FSUB, FMUL, FMIN, FMAX, FFMA, I2F, F2I | `L` | `P` | 4 |
| SFU | FRCP, FRSQ, FEX2, FLG2 | `S` (2) | `32/S` (16) | 8 |
| LSU | Loads, stores, atomics | see §8 | see §8 | see §8 |

- **Pipelining.** Units are pipelined: a new pass enters every cycle, so occupancy is the number of
  passes. Latency counts from the last pass entering to its result being written back.
- **Passes.** The VALU, FPU and SFU write each pass back as it completes. The instruction completes
  with its last pass.
- **V_CMP** builds its 32-bit mask over the P passes and writes the scalar destination once at the end.
- **V_SHFL and V_READLANE** first read all P slices of `va` into a 32-lane staging register (P cycles),
  then select (P cycles). That is why their occupancy is doubled.
- **Branches** resolve in the SALU, and the new PC is written at W.

## 8. Load/store unit (`mgpu_lsu`, with `mgpu_agen`)

### 8.1 Address generation and precise faults

1. During the first `P` cycles, the LSU receives the address register one slice per cycle and
   computes the 32 lane addresses (`va + sext(imm)`, or the scalar address for S_LW/S_SW).
2. With the last slice (cycle *t* + 1 + *P*), it checks every active lane: misaligned first, then out
   of range; the lowest faulting lane wins.
3. If any lane faults, the instruction ends here with a fault record, before any request has been
   issued ([MEM-3]).
4. Otherwise the same analysis gives the number of segments, the bank-conflict degree or the active
   lanes, and so the occupancy (§8.2–8.4). The scheduler learns it then; until then the LSU counts as
   busy. This loses nothing: the next LSU instruction could not issue before *t* + 1 + *P* anyway,
   unless EXEC = 0, whose occupancy (`P`, or `P` + 1 for a shared load or store) is known at issue,
   like that of the scalar accesses (`P` + 1).

### 8.2 Global loads and stores (coalescing)

The active lanes' addresses are grouped by 128-byte segment (`addr[31:7]`), producing `n_seg`
distinct segments (1 to 32), in ascending order of each segment's lowest lane:

- **Load.** One READ is issued per segment, one per cycle, on the LSU port. Each lane takes its word
  from its segment's response. The vector write happens when the last response arrives. The warp
  stays `in_flight` until then.
- **Store.** One WRITE is issued per segment, with a word mask of the lanes it covers. Colliding lanes
  are merged into one word in ascending lane order, so the highest lane wins ([MEM-4]). The
  instruction completes when the last request has been *sent*. Each send increments `stores_out`, and
  each acknowledgement decrements it.
- **Scalar S_LW / S_SW** behave as single-lane accesses.

The LSU handles one instruction at a time. Its occupancy is `P` (addresses) plus `n_seg` (request
issue).

### 8.3 Shared memory (in `mgpu_lsu`)

Shared memory is 16 KiB in 32 banks, each 4 bytes wide (a RAM of 128 words); word address *a* lives in bank *a* mod 32. In each
cycle, every bank serves one word, and all lanes that read the same word get it in that cycle
(broadcast).

The **conflict degree** `d` is the largest number of *distinct* words any one bank must serve for the
instruction. A shared load or store occupies the LSU for `P + d` cycles, and its latency is 1.
`sh[tid]` has `d = 1`; `sh[2*tid]` has `d = 2`.

A store writes lanes in ascending order within each bank cycle, so the highest lane wins.

### 8.4 Atomics

- **Shared atomics** (`.S`) execute in the LSU on the shared-memory array, one active lane per
  cycle, in ascending lane order. They occupy the LSU for `P + n_active` cycles, with latency 1.
- **Global atomics** are sent to the atomic unit in front of memory (top.md §5), one request per segment,
  carrying the lanes of that segment in ascending order. Each request returns the old values. The warp
  waits for all responses. Lanes in different segments are applied segment by segment, which is
  still ascending lane order within each word.

## 9. Barriers and fences (in `mgpu_core`)

The barrier records its PC when the first **BAR** issues. A BAR that issues at a different PC while
the barrier is active faults at issue ([BAR-2]), with `info` = the recorded PC. Otherwise:
1. BAR completes in the SALU and the warp sets `wait_bar`.
2. The warp has **arrived** once its stores are acknowledged (`stores_out = 0`). This gives [BAR-4]
   ordering for global memory; shared stores complete synchronously.
3. **Release** ([BAR-3]): when at least one warp is waiting and every live, non-exited warp has
   arrived, all of them clear `wait_bar` in the same cycle and continue at PC + 4. A warp's EXIT can
   complete this condition.

**FENCE** completes in the SALU, then waits until `stores_out = 0` ([MM-4]).

## 10. CLOCK and performance counters

**CLOCK** is a per-core 32-bit cycle counter, reset to 0 when the block starts. `S_GETSR` and
`V_GETSR` read the value at their issue cycle ([SR-3]).

The timing model reports the counters below. The RTL has no performance-counter logic: it provides
only CLOCK and the host `CYCLES` register.

| Counter | Counts |
|---|---|
| `cycles` | Cycles from the launch until the end |
| `issued` | Instructions issued |
| `issue_<unit>` | Instructions issued to each unit |
| `busy_<unit>` | Cycles each unit is occupied |
| `lane_slots` | Sum of active lanes over vector instructions |
| `stall_empty` | Cycles with no live warp able to issue, split by reason: `mem` (a warp waits for a load), `bar`, `fence`, `ifetch` (buffer empty), `unit` (ready warp, busy unit or full memory queue), `inflight` (all ready warps already have an instruction in flight) |
| `mem_reads`, `mem_writes`, `mem_atomics` | Segment requests |
| `icache_hits`, `icache_misses` | I-cache lookups |
| `shared_conflict_cycles` | Extra cycles caused by bank conflicts (`d − 1` summed) |

## 11. Timing contract

These rules define the cycle count of a launch. The timing model implements them exactly, and the RTL
is checked against it cycle for cycle ([`verification.md`](verification.md)).

### 11.1 Launch and dispatch

- Launch validation takes 1 cycle (cycle 0).
- A block is dispatched to the lowest-numbered idle core in the next cycle: cycle 1 for the first
  blocks, or the cycle after a core becomes idle.
- Warp *w* of a block started at cycle `s` requests its first fetch at `s + 1 + w`.

### 11.2 Issue and completion

When warp *w* issues instruction *I* to unit *U* at cycle *t*:
- Scalar operands and EXEC are read at *t*. Vector operand read starts at *t* + 1, and the first pass
  enters *U* at *t* + 2.
- *U* must be free at *t* + 2 (`free_at(U) ≤ t + 2`), and is then busy until
  `free_at(U) = t + 2 + occ(I)`.
- A **global memory** instruction (S_LW, S_SW, V_LW, V_SW, global V_ATOM, whatever EXEC is) also
  needs room in its core's memory queue: at most 30 of the core's segment requests may have been made
  before cycle *t* and not be accepted before *t* (§11.4). The queue holds 64 (`LSU_QUEUE`), enough
  for this instruction's 32 requests and the 2 that the previous LSU instruction may still have to
  send. In the RTL the arbiter signals this as `lsu_room`.
- The instruction completes (writes back) at `c = t + 2 + occ(I) + lat(I) − 1`.
- The warp is ready again at `c + 1`, if its instruction buffer is valid by then.

Shared-memory and LSU occupancy include the conflict and segment terms of §8.

### 11.3 Fetch

- One fetch request is served per cycle per core, in round-robin order among the warps that need one.
- **Hit:** a request at cycle *f* makes the buffer valid at *f* + 2.
- **Miss:** the I-cache sends a READ at *f* + 1. The buffer is valid at `done + 2`, where `done` is
  the cycle the memory model completes the read (§11.4).
- Sequential instructions request PC + 4 at *t* + 1. Branches request their next PC at *c*. A warp
  that has executed EXIT fetches nothing.

### 11.4 Memory

The memory system is shared by all cores and both ports of each core:
- It accepts at most one segment request every `T_seg` cycles. A request made at cycle *r* is
  accepted at `a = max(r, mem_free)`, and then `mem_free = a + T_seg`.
- Requests are taken in the order they are made: by request cycle *r*, and within a cycle by core
  index, the LSU port before the I-fetch port.
- A READ completes at `a + T_mem + 8` (the eight data beats).
- A WRITE is acknowledged at `a + T_mem`.
- An ATOMIC is executed by the atomic unit (top.md §5). Its READ is accepted at `a` and is complete
  at `done = a + T_mem + 8`. The write-back is accepted in that same cycle, and the memory takes no
  other request before it: `mem_free = done + T_seg`. The old values are available at `done`.
- The LSU sends its segment requests at consecutive cycles: request *k* at `t + 2 + P + k`.
- A **global load** completes at `max(done_k) + 1`.
- A **global store** completes at `t + 2 + P + n_seg − 1`; each acknowledgement lowers `stores_out`
  when it arrives.

### 11.5 Barriers, fences, exit

- A BAR completes at *c* like any SALU instruction. It arrives at `max(c, last store ack)`.
- Release happens at the arrival time of the last arriving warp, or at the completion of the EXIT
  that leaves only waiting warps. Every released warp is ready at `release + 1`.
- FENCE behaves like BAR's store wait, without the barrier.
- EXIT frees the slot at *c*. The block is done when the last warp has exited and every store is
  acknowledged; the core is idle in the next cycle.

### 11.6 End of launch

The launch ends at the first cycle in which every block is done, or when a fault is reported. Then
`CYCLES` equals that cycle number.

## 12. Notes on the choices *(informative)*

- **Narrow lanes (`L = 8`).** A 32-lane FPU is 32 FFMA datapaths. Eight datapaths running four passes
  cost a quarter of the area, and with 8 warps the VALU and FPU stay busy anyway. This is checked in
  [`performance.md`](performance.md).
- **Four VRF copies instead of an operand collector.** This trades block RAM for simpler control:
  all of a pass's operands are read in one cycle. An operand collector would need fewer copies at the
  cost of an extra pipeline stage and arbitration; it is a later optimization.
- **No data cache.** Coalescing plus warp interleaving is how GPUs tolerate DRAM latency. The
  instruction cache *is* needed: without it, every instruction would cost a full memory round trip.
