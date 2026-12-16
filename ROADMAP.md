[English](ROADMAP.md) · [Русский](ROADMAP.ru.md) · [All roadmaps](https://github.com/MaxRust-Labs/.github/blob/main/ROADMAP.md) · [Milestone 0.2.0](https://github.com/MaxRust-Labs/max-server/milestone/1)

# max-server · 0.2.0

Ship a self-hosted API with mock instances and no dashboard.

Each row links to its GitHub issue. Versions are targets, not published tags.

| Version | Work | Acceptance criteria |
|---|---|---|
| [0.1.0](https://github.com/MaxRust-Labs/max-server/issues/1) | Set up Axum, Tokio, configuration and redacted logging | Check startup, /health, /ready and invalid configuration |
| [0.1.1](https://github.com/MaxRust-Labs/max-server/issues/2) | Define ClientBackend, capabilities, events and errors inside the server | Report operations unsupported by the selected protocol |
| [0.1.2](https://github.com/MaxRust-Labs/max-server/issues/3) | Create, list and delete instances | Deleting one instance preserves the sessions and events of another |
| [0.1.3](https://github.com/MaxRust-Labs/max-server/issues/4) | Simulate Mobile and Web with distinct capabilities | Run two instances offline and expose mock status in API responses |
| [0.1.4](https://github.com/MaxRust-Labs/max-server/issues/5) | Describe /v1/version, /v1/instances, status and capabilities in OpenAPI 3.1 | Verify /openapi.json, instance creation, reads and deletion, and rejection without an API key |
| [0.1.5](https://github.com/MaxRust-Labs/max-server/issues/6) | Add SQLite storage and configuration migrations | Restart preserves settings and keeps deleted instances absent |
| [0.1.6](https://github.com/MaxRust-Labs/max-server/issues/7) | Specify WebSocket events and signed webhooks with examples | Validate sample events against schemas. Delivery follows in 0.4 and 0.5 |
| [0.1.7](https://github.com/MaxRust-Labs/max-server/issues/8) | Prepare separate Mobile and Web adapters behind Cargo features | Build mobile, web and both together. Each single build excludes the other library |
| [0.1.8](https://github.com/MaxRust-Labs/max-server/issues/9) | Prepare Dockerfile, Compose and startup instructions | A fresh install starts the mock server via docker compose up and persists data |
| [0.2.0](https://github.com/MaxRust-Labs/max-server/issues/10) | Ship a self-hosted API with mock instances and no dashboard | Verify isolation, authorization and OpenAPI conformance. Schedule live connections for 0.3 |

Related work · [max-rust#5](https://github.com/MaxRust-Labs/max-rust/issues/5) · [max-web#7](https://github.com/MaxRust-Labs/max-web/issues/7) · [max-sdks#2](https://github.com/MaxRust-Labs/max-sdks/issues/2)

## When MAX changes

Plan daily checks of public Mobile and Web versions and offline tests via [MAX Watch](https://github.com/MaxRust-Labs/.github/issues/3). Server changes can be silent. Verify live behavior manually before releases and after incident reports. Keep account data out of CI.

Add a regression test for each confirmed break. A critical fix takes the next free patch number on the affected project. Shift planned numbers in both roadmaps and issues, and port the fix to main. Never reuse tags.
