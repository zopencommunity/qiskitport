[![Automatic version updates](https://github.com/zopencommunity/qiskitport/actions/workflows/bump.yml/badge.svg)](https://github.com/ZOSOpenTools/qiskitport/actions/workflows/bump.yml)

# qiskit

Qiskit is an open-source SDK for working with quantum computers at the level of extended quantum circuits, operators, and primitives

# Installation and Usage

Use the zopen package manager ([QuickStart Guide](https://zopen.community/#/Guides/QuickStart)) to install:
```bash
zopen install qiskit
```

# Building from Source

1. Clone the repository:
```bash
git clone https://github.com/zopencommunity/qiskitport.git
cd qiskitport
```
2. Build using zopen:
```bash
zopen build -vv
```

See the [zopen porting guide](https://zopen.community/#/Guides/Porting) for more details.

# Documentation


# Troubleshooting

# Contributing
Contributions are welcome! Please follow the [zopen contribution guidelines](https://github.com/zopencommunity/meta/blob/main/CONTRIBUTING.md).

## Building on z/OS (cross-compilation)

qiskit's Rust core (`qiskit._accelerate`) is cross-compiled on a LoP
(Linux on Power) machine with IBM's cross rustc targeting `s390x-ibm-zos`,
and the extension module is linked ON z/OS (there is no z/OS binder on LoP).
The pure-Python part is built with the standard zopen Python pipeline using
the prebuilt `.so`.

Prerequisites and mechanism are identical to the `qrmiport` pure-Rust port;
see `patches/README.md` for the crate overlay and source patches. Key
z/OS-link facts validated by this port:

- the extension must be linked with the **C++ driver** (`clang++`): DLLs
  linked with the plain C driver fail to load with `CEE3595S ... does not
  contain a CELQSTRT CSECT`
- the Python import side-deck (`libpython3.12.x`) must be passed as a
  **positional linker input**, not via `-Wl,-x` (that is the export control)
- the DLL must be linked with a **flat output name** and moved into the
  package afterwards (a subdirectory path in `-o` breaks the auto-generated
  export side-deck)
- the module-init symbol must be anchored (a compiled reference) so the
  binder's autocall pulls the extension objects and their dependency closure
  from the archive

`import qiskit` additionally requires `rustworkx`, which is not yet
available on z/OS; `qiskit._accelerate` itself is fully functional.
