# PROJECT_NAME

Created with Create GPUI App.

- [`gpui`](https://gpui.rs/)
- [GPUI documentation](https://gpui.rs/)
- [GPUI installation guide](https://gpui.rs/docs/installation/)
- [GPUI examples](https://gpui.rs/docs/examples/)

## Usage

- Ensure Rust is installed - [Rustup](https://rustup.rs/)
- Run your app with `cargo run`

## Platform features

`gpui_platform` only needs the features for the OS you build on. The workspace
root pins shared dependency versions, and the member crate enables features
with target-specific dependencies:

| OS      | `gpui_platform` features |
| ------- | ------------------------ |
| macOS   | `font-kit`               |
| Windows | none                     |
| Linux   | `wayland`, `x11`         |

Crate default features stay enabled; the target-specific dependency only adds
the `gpui_platform` features needed by the OS being built. Keep `gpui` and
`gpui_platform` on the same GPUI release series (`0.3.x`); GPUI treats
different 0.x minor releases as incompatible.
