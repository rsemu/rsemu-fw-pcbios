# rsemu-fw-pcbios

[![CI](https://github.com/rsemu/rsemu-fw-pcbios/actions/workflows/ci.yml/badge.svg)](https://github.com/rsemu/rsemu-fw-pcbios/actions/workflows/ci.yml)
[![crates.io](https://img.shields.io/crates/v/rsemu-fw-pcbios.svg)](https://crates.io/crates/rsemu-fw-pcbios)
[![docs.rs](https://img.shields.io/docsrs/rsemu-fw-pcbios)](https://docs.rs/rsemu-fw-pcbios)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

A PC BIOS generated in Rust for the rsemu emulator's PC machines.

Part of [rsemu](https://github.com/rsemu/rsemu), a multiplatform emulator in
pure Rust built bottom-up on a generic framework. rsemu is split into one
crate per family (CPU cores, device families, buses, host frontends), each in
its own repository under [github.com/rsemu](https://github.com/rsemu), so a
program can depend on exactly the parts it runs. `rsemu` itself is the CLI and
browser frontend over all of them.

## Using it

```toml
[dependencies]
rsemu-fw-pcbios = "0.2"
```

Generate a 64 KiB ROM for a single-processor PC/AT. Bind the returned
bytes to the `pc-at` machine's `bios` media slot.

```rust
use rsemu_fw_pcbios::pcbios;

fn main() {
    let rom = pcbios::image();
    assert_eq!(rom.len(), pcbios::SIZE);
}
```

For boards with multiple processors, use `pcbios::image_for_machine`
to derive the firmware tables from the machine description. The default
features include `std` and `fw-pcbios`. Keep `fw-pcbios` enabled when
disabling `std`.

## Developing

Clone [rsemu-dev](https://github.com/rsemu/rsemu-dev) and run these commands
from its root.

```sh
./clone-all.sh
cd crates/rsemu-fw-pcbios
cargo test --all-features
```

The script checks out the crates side by side and writes
`crates/.cargo/config.toml`. Run Cargo inside the crate directory to use
the local dependencies. Each checkout has its own Git history.

See [the project guidelines](https://github.com/rsemu/rsemu/blob/master/CLAUDE.md)
for design rules, source provenance and commit conventions.

## License

MIT. See [LICENSE](LICENSE).
