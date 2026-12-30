# Changelog

## Unreleased

- Reject empty and duplicate Origin headers during the handshake.
- Remove dated local test, lint, and build results from the development guide.
- Clarify the process-plugin protocol boundary without implying that Core ships a process host.

## 0.1.0-alpha.1

- Add a bounded standalone Tokio WebSocket listener with graceful shutdown and typed session APIs.
- Add local protocol, lifecycle, configuration, and sensitive-debug-output tests.
