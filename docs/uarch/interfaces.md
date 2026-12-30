# Module interfaces

Conventions:
- Every channel is a **valid/ready** handshake. A transfer happens in a cycle where both `valid` and
  `ready` are 1.
- Once `valid` is raised, the payload must hold steady until the transfer happens.
- `ready` may depend on `valid`, but `valid` must not depend on `ready`.
- Widths use the parameters of [README.md](README.md) §2: `C` cores, `W` warp slots, `L` lanes,
  `P = 32/L` passes, `WID = log2(W)`.

## 1. Host CSR port (`mgpu_top`)

| Signal | Dir | Width | Meaning |
|---|---|---|---|
| `csr_valid` | in | 1 | Request |
| `csr_ready` | out | 1 | Always 1: one request per cycle |
| `csr_write` | in | 1 | 1 = write, 0 = read |
| `csr_addr` | in | 8 | Byte offset (ISA §13.1); bits [1:0] are ignored |
| `csr_wdata` | in | 32 | Write data |
| `csr_rvalid` | out | 1 | Read data valid, one cycle after the read request |
| `csr_rdata` | out | 32 | Read data |
| `irq_done` | out | 1 | One-cycle pulse when a launch ends (`busy` falls) |

## 2. Memory port (`mgpu_top` ↔ memory)

Four channels, like AXI's address, write-data, read-data and write-response channels. Read data and
write acknowledgements have separate channels, because a READ's data and a WRITE's acknowledgement can
complete in the same cycle and neither may be delayed (core.md §11.4). The GPU is always ready for
read data and acknowledgements.

**Request channel**

| Signal | Dir | Width | Meaning |
|---|---|---|---|
| `mreq_valid` / `mreq_ready` | out / in | 1 / 1 | Handshake. Memory accepts a request when it is free (one every `T_seg` = 8 cycles) |
| `mreq_op` | out | 2 | 0 READ, 1 WRITE |
| `mreq_addr` | out | 32 | Segment address, 128-byte aligned |
| `mreq_tag` | out | 16 | Returned with the response |
| `mreq_mask` | out | 32 | WRITE: word enables (bit *i* = word *i* of the segment) |

**Write-data channel**: the 8 beats of a WRITE, beat *k* in cycle `a + k`, where `a` is the cycle
the request is accepted (beat 0 comes with the request).

| Signal | Dir | Width | Meaning |
|---|---|---|---|
| `mwd_valid` | out | 1 | Beat valid |
| `mwd_data` | out | 128 | Words 4*k* .. 4*k*+3 in beat *k* |
| `mwd_last` | out | 1 | Beat 7 |

**Read-data channel**: the 8 beats of a READ, in cycles `a + T_mem + 1` … `a + T_mem + 8`.

| Signal | Dir | Width | Meaning |
|---|---|---|---|
| `mrd_valid` | in | 1 | Beat valid |
| `mrd_tag` | in | 16 | The request's tag |
| `mrd_data` | in | 128 | Words 4*k* .. 4*k*+3 in beat *k* |
| `mrd_last` | in | 1 | Beat 7 |

**Write-acknowledgement channel**: in cycle `a + T_mem`, once the WRITE is applied.

| Signal | Dir | Width | Meaning |
|---|---|---|---|
| `mack_valid` | in | 1 | Acknowledgement |
| `mack_tag` | in | 16 | The request's tag |

Atomics never appear on this port: the atomic unit turns each one into a READ followed by a WRITE
(top.md §5).

## 3. Dispatcher ↔ core

| Signal | Dir (core) | Width | Meaning |
|---|---|---|---|
| `start` | in | 1 | Start a block; taken when the core is idle or in its `block_done` cycle |
| `new_launch` | in | 1 | With `start`: first block of a launch (invalidate the I-cache, reset round-robin pointers) |
| `entry`, `block_id`, `block_dim`, `grid_dim` | in | 32 each | Launch parameters of the block |
| `num_warps` | in | 6 | `ceil(block_dim / 32)` |
| `args` | in | 8×32 | `ARG0`–`ARG7` |
| `mem_last` | in | 32 | `MEM_SIZE − 4` |
| `idle`, `block_done` | out | 1 | No block; first cycle after the block completed |
| `kill` | in | 1 | Abort the block at once (only after its memory traffic has settled) |
| `halt_in`, `fault_go` | in | 1 | Issue nothing this cycle; the core may report its fault |
| `fault_want`, `fault_det`, `fault_clk` | out | 1, 1, 32 | A fault would issue (ignoring `halt_in`); a fault was detected; its issue clock |
| `busy_ops`, `mem_quiet` | out | 1 | Instructions in flight; no memory request outstanding |

The fault itself is reported as a record on the core's retire port (top.md §6).

## 4. Core ↔ memory arbiter (per core, two ports)

The **I-fetch port** uses the READ subset of §2, with request and response channels only. The **LSU
port** uses the full request, write-data and response channels of §2, plus atomic requests:

| Signal | Dir (core) | Width | Meaning |
|---|---|---|---|
| `lreq_atomic` | out | 1 | This request is an atomic, not a READ/WRITE |
| `lreq_aop` | out | 3 | ADD, MIN, MAX, XCHG, AND, OR (funct[2:0]) |
| `lreq_lanes` | out | 32 | Participating lanes |
| `lreq_offs` | out | 32×5 | Word offset within the segment, per lane |
| `lreq_operands` | out | 32×32 | Operand per lane |

The arbiter adds the `{core, port}` bits to the tag on the way out and strips them on the way back.

### 4.1 As built in Phase 5b (`mgpu_core`)

The core's ports are the segment-wide form of §3 and §4. The Phase 5c top adds the beat conversion,
tags and arbitration:

| Port | Signals | Meaning |
|---|---|---|
| Dispatch | `start`, `new_launch`, `entry`, `block_id`, `block_dim`, `grid_dim`, `num_warps`, `args`, `mem_last` | `start` is taken when the core is idle or in its `block_done` cycle; `new_launch` invalidates the I-cache |
| Status | `idle`, `block_done`, `kill` | `block_done` is high in the first cycle after the block completes (all warps exited, stores acknowledged); `kill` aborts the block at once |
| I-fetch | `if_req_{valid,addr,id}`, `if_resp_{valid,id,data}` | READ of one segment; `id` = the slot of the warp that missed; data is the whole segment (32 words) in the response cycle |
| LSU room | `lsu_room` (in) | The arbiter's LSU queue has space: a global memory instruction may issue (core.md §11.2) |
| LSU request | `lsu_req` (`mreq_t`) | One segment per cycle: kind, `{warp, segment index}` tag, address, WRITE mask and data, ATOMIC lanes, offsets, operands and operation |
| LSU responses | `rd_*`, `at_*`, `ack_*` | READ segment data, ATOMIC old values per lane, WRITE acknowledgements; each at most one per cycle |
| Faults | `halt_in`, `fault_go`, `fault_want`, `fault_det`, `fault_clk`, `busy_ops`, `mem_quiet` | Coordination between cores (top.md §6) |
| Retire | `ret_valid`, `ret` (`retire_t` × NRET) | One record per completed instruction (`mgpu_record` fields plus the issue clock); a fault is a record with event 3 |

A response is delivered in its completion cycle as defined in core.md §11.4 (a READ at
`a + T_mem + 8`).

## 5. Core-internal pipeline interfaces

The types are in `rtl/pkg/mgpu_core_pkg.sv`. `WB = log2(W)`.

**Instruction buffers (`mgpu_fetch` ↔ core), per warp slot:** the core drives `req`, `req_pc` and
`consume`; fetch returns `grant`, `ibuf_valid`, `ibuf_word`, `ibuf_ctrl` (`ctrl_t`, already
decoded) and `ibuf_ff` (fetch fault).

**Issue packet (`ipkt_t`).** Formed in the issue cycle *t*, it passes through two stage registers and
enters its unit at *t* + 2:

| Field | Meaning |
|---|---|
| `valid`, `warp`, `pc`, `word` | Identity of the instruction |
| `clock` | CLOCK at issue |
| `ctrl` | Decoded `ctrl_t` |
| `exec` | EXEC, sampled at issue |
| `sa`, `sb`, `sc`, `sd` | S[ra], scalar B (S[rb] or immediate), S[rc], S[rd] |
| `bcast` | Operand B is `sb` in every lane |
| `gsr`, `gsr_lin`, `gsr_base` | V_GETSR: lane *i* of `va` = `gsr_base` + (`gsr_lin` ? *i* : 0) |

The stage registers also carry the unit number and, for a fault found at issue, its code, lane and
info.

**Vector operands.** The core drives each bank's read port (below) and hands each unit the slices
`sl_a`, `sl_b`, `sl_c`, `sl_d` (`L`×32 bits: va, vb, vc and the old vd) from the bank of the warp it
is serving, one pass per cycle from *t* + 2.

**Unit outputs:**

| Output | From | Contents |
|---|---|---|
| Retire record (`retire_t`) | Every unit | One per completed instruction, including any scalar write (`sw_*`), which the core applies to the scalar register file |
| Vector write (`vwr_t`) | VALU, FPU, SFU, LSU | `valid`, `warp`, `rd`, 32-bit lane mask, 32×32 data |
| `br_valid`, `br_pc`, `fence` | SALU | Branch redirect; FENCE completed |
| `occ_valid`, `occ_n`, `fault`, `fault_code`, `fault_lane`, `fault_info`, `fault_pkt` | LSU | Occupancy report and address faults (core.md §8.1) |
| `req` (`mreq_t`) | LSU | Segment request (§4.1) |

**Vector register file (`mgpu_vrf`):**
- Read, per warp bank: `re`, `rpass` (the pass), `rreg` (four register numbers, one per copy) and
  `rdata` (four slices of `L`×32 bits), valid the next cycle.
- Write, six ports: `we`, `wwarp`, `wreg`, a 32-bit lane mask `wmask` and 32×32 bits `wdata`. A write
  goes to all four copies.
- `init` clears the valid bits at block start.

**Scalar register file (`mgpu_srf`):** five read ports and three write ports, each indexed
`{warp, reg}`, plus `init` with the arguments and launch EXEC values.
