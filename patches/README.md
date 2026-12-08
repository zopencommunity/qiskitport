# qiskitport patches

## zos.patch
Applied to the qiskit 2.6.3 source tree to enable z/OS cross-compilation of
the Rust workspace (`qiskit._accelerate`) on Linux-on-Power:

1. `Cargo.toml` — adds a `[patch.crates-io]` section redirecting crates
   without upstream z/OS support to the z/OS crate overlay on the LoP build
   machine (`~/rust_overlays`): pyo3 (v0.29.2 with the IBM z/OS patches from
   rust-scripts), target-lexicon, libc (IBM rust-libc fork), getrandom
   (0.2/0.3/0.4), mio, socket2, stacker (stub), crossterm (stub),
   atomic-wait (stub), binrw_derive, wide, nalgebra (0.34 + 0.35), rsgridsynth.
   Also sets `lto = false` (fat LTO pulls std bitcode with inline asm through
   the z/OS cross backend, which is not supported).
2. `crates/pyext/Cargo.toml` — `crate-type = ["cdylib", "rlib"]`: the cdylib
   cannot be linked on LoP (no z/OS binder); the extension is linked on z/OS
   from the collected GOFF objects.
3. `crates/*/src/lib.rs` — `#![feature(let_chains)]` (plus
   `slice_take`/`slice_as_chunks`/`unbounded_shifts` where used): the IBM
   cross rustc is 1.86-nightly while qiskit requires 1.89+ language/library
   features; the toolchain is nightly so the feature gates compile.
4. `is_multiple_of` → `% n == 0` rewrites and two `let`-chain rewrites in
   `crates/passmanager` (`unsigned_is_multiple_of` and `let` chains are not
   stable in rustc 1.86).

## setup.py.patch
If `qiskit/_accelerate.abi3.so` exists (cross-compiled + linked by the port's
`zopen_init`), ship it as package data instead of invoking cargo via
setuptools-rust. The `qiskit/capi/_ctypes.py` and C API headers that
setuptools-rust would generate are retrieved from the LoP build output.

## Cargo.lock.zos
Known-good dependency lock file (copied over `Cargo.lock` by `zopen_init`
before the source transfer). It pins the dependency versions that resolve
against the z/OS crate overlay; the upstream lock pins registry crates that
lack z/OS support and would defeat the `[patch.crates-io]` overrides.

## Known limitations
- `stacker` is stubbed (no platform stack switching on z/OS): recursion depth
  is bounded by the normal thread stack.
- `crossterm` is stubbed (terminal size detection returns the default).
- `atomic-wait` uses a polling fallback (z/OS has no futex primitive).
- `rustworkx` (hard runtime dependency of the full `qiskit` API) is not yet
  available on z/OS; the check phase therefore exercises
  `qiskit._accelerate` directly through a stub package.
- The LoP build uses `--ignore-rust-version` (crates declare rustc 1.88+
  MSRV; the cross toolchain is 1.86-nightly and compiles them fine).
