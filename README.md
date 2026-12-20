# SigmaOS-action-center

Action/notification center for SigmaOS — keyed action registry with persistent store.

- **Category:** Desktop/UI
- **Engine:** desktop
- **Language:** Rust

## Usage

```sh
sigmaos-action-center [--store PATH] <command>
# commands: register <key> <value> · unregister <key> · get <key> · list · stats
```

Central registry for user-facing actions/notifications surfaced by desktop components.

## Build & Test

```sh
cargo build
cargo test
```

Tests follow AAA pattern (`tests/integration_test.rs`).

Part of the SigmaOS multi-repository component ecosystem.

## See Also

- [SigmaOS](https://github.com/AaryanSinghChauhan09/SigmaOS) — fleet connector and registry
