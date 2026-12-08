# AI-Terminal
An MIT-licensed, Rust-first, terminal-centric development environment for human-directed AI engineering.

**Status:** founding specification / pre-alpha. No usable desktop application exists in this package. The policy example is not an operating-system sandbox.

## Why
Use existing coding agents and native development tools without recreating a full extension-driven IDE. Keep the operator in control of sessions, repository changes, credentials and permissions. Work without AI, accounts or a hosted AI-Terminal service.

## Get involved
Read [vision](docs/01-VISION.md), [PRD](docs/02-PRD.md), [architecture](docs/03-ARCHITECTURE.md), [security](docs/04-SECURITY.md) and [roadmap](docs/08-DELIVERY.md). Discuss design changes before major pull requests. See CONTRIBUTING.md and SECURITY.md.

## Scope v0.2
Linux, Windows and macOS together; live detachable sessions; API-token and CLI AI connections; optional local inference; on-demand developer tool adapters; platform interfaces for a future AI-first OS. All are specifications, not implemented features. See docs/00-INDEX.md.

## Prototype
Install stable Rust using rustup; `cargo test --workspace` exercises the illustrative policy model. Generate and commit Cargo.lock before enabling locked CI. The desktop application is intentionally not yet implemented.

## License
MIT, Copyright (c) 2026 GX Protocol. Apache-2.0 is under consideration; MIT remains active. Third-party components retain their own licenses. AI provider subscriptions and terms are separate.
