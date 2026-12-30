# Contributing

## Setup

You need Python 3.11 or newer and a Rust toolchain.

```bash
pip install -e ".[test,rtl]"
```

The `rtl` extra brings cocotb and a bundled Verilator.

## Checks

CI (`.github/workflows/ci.yml`) runs these on every push to `main` or `dev` and on pull requests.
Run the ones that cover your change before committing.

```bash
cargo fmt --manifest-path rust/Cargo.toml --all --check
cargo clippy --manifest-path rust/Cargo.toml --release --all-targets -- -D warnings
cargo test --manifest-path rust/Cargo.toml --release -p mgpu-core
python tools/gen_isa.py --check
python tools/gen_sfu_tables.py --check
python -m pytest -q                        # RTL tests run too if the rtl extra is installed
python -m pytest -q -m "not rtl"           # without the slow RTL tests
python -m mgpu.fuzz --seeds 500            # model vs engine
make -C rtl lint
python -m pytest -m rtl -q                 # RTL units, core and GPU in lockstep
```

After changing Rust code, rerun `pip install -e .` so Python picks up the new engine.

## Rules of the design

- **The spec comes first.** Behaviour is defined by [`docs/isa`](docs/isa/MGPU-32-ISA.md). Resolve an
  ambiguity there (and record it in [`clarifications.md`](docs/isa/clarifications.md)) before
  changing code.
- **Generated files** are never edited by hand. Edit `spec/` and rerun the generators.
- **Timing** is defined by [`core.md`](docs/uarch/core.md) §11. The timing model and the RTL must
  agree exactly, so a timing change updates the document, `rust/mgpu-core/src/timing.rs`, the RTL and
  [`performance.md`](docs/uarch/performance.md) together.
- **RTL** must lint clean under `verilator -Wall`; a waiver needs a comment that says why.

## Commits and branches

- Work on `dev`; `main` is updated by pull request.
- Make small commits, each a complete step that passes its tests.
- Finished phases are tagged `bpN-name` with an annotated tag, and listed in
  [`CHANGELOG.md`](CHANGELOG.md).
