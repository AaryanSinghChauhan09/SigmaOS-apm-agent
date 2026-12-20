# SigmaOS-apm-agent

Supervised service lifecycle agent for SigmaOS — add/remove/start/stop/restart/status for managed services.

- **Category:** System
- **Engine:** supervision
- **Language:** Rust

## Usage

```sh
sigmaos-apm-agent [--file PATH] <command>
# commands: add <name> · remove <name> · start|stop|restart <name> · status [name] · stats
```

Agent-process model for service supervision; state persists via `--file PATH`.

## Build & Test

```sh
cargo build
cargo test
```

Tests follow AAA pattern (`tests/integration_test.rs`).

Part of the SigmaOS multi-repository component ecosystem.

## See Also

- [SigmaOS](https://github.com/AaryanSinghChauhan09/SigmaOS) — fleet connector and registry
