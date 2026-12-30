# Changelog

Each release is a *breakpoint*: an annotated git tag where the work was complete and reviewed.

## Unreleased

- **Fixed: the GPU lost memory requests** when warps gathered or scattered across many segments,
  because nothing kept a core from overflowing the arbiter's queue. A global memory instruction now
  issues only when the queue has room ([`core.md`](docs/uarch/core.md) §11.2), in the RTL and in the
  timing model.
- Fixed: memory request ordering at the 32-bit cycle counter's wrap, and a 6-bit store counter that
  could wrap.
- Fixed: a timed launch left `MAX_BLOCK_DIM` and, after an error, `CLOCK` changed; idle cycles were
  attributed inconsistently.
- Lint passes on Verilator 5.054, and tests can no longer pass without running anything.
- RTL: the sources now pass through sv2v and Yosys (`tools/synth.py`). Resource numbers are not
  recorded yet.
- Added this changelog and [`CONTRIBUTING.md`](CONTRIBUTING.md).

## bp7-rtl-top (2026-11-01)

- Multi-core GPU: host registers, block dispatcher, memory arbiter, atomic unit, AXI4-Lite adapter.
- Vector register file, shared memory and I-cache lines moved into RAMs.
- Whole-GPU lockstep with 1, 2 and 4 cores, cycle-exact against the timing model.
- Global atomics are timed as a read-modify-write unit in front of memory, which changes some
  numbers in [`performance.md`](docs/uarch/performance.md).
- Synthesis flow (`tools/synth.py`).

## bp6-rtl-core (2026-10-31)

- One complete core in RTL, in lockstep with the Rust engine and cycle-exact against the timing
  model.
- Timing model fixes: memory requests are served in request order, and a warp waiting at a barrier
  prefetches PC + 4.

## bp5-rtl-units (2026-10-31)

- Integer, floating-point and special-function units in SystemVerilog, verified bit-exactly.

## bp4-uarch (2026-10-31)

- Microarchitecture specification and cycle-level timing model.

## bp3-toolchain (2026-10-31)

- Assembler, disassembler, runner, host API and kernel suite.

## bp2-simulator (2026-10-30)

- Python reference model and Rust engine (PyO3 and C ABI), differential fuzzing, CI.

## bp1-isa-spec (2026-10-30)

- Normative ISA v1.0, machine-readable instruction table and bit-exact SFU.
