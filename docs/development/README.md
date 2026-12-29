# Development

Requires Rust 1.85 or later and Cargo. CI runs formatting, tests, lint, and release builds on Rust
1.85 and stable. Run `cargo fmt --check`, `cargo test --locked --all-targets`,
`cargo clippy --locked --all-targets --all-features -- -D warnings`, and
`cargo build --release --locked`.

Tests should cover handshake rejection, message/frame limits, cancellation, close and drain
behavior, overload admission, concurrent send/receive, and payload-safe diagnostics. Release
validation additionally needs Autobahn conformance, ingress tests, and realistic connection load and
soak measurements.

Use hosted workflow results for CI status. The repository's tests do not establish Autobahn
conformance, ingress interoperability, or representative connection load; those remain separate
release checks.
