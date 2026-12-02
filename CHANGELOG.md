# Changelog

## Unreleased

## 0.1.0 (2026-12-02)

Initial extraction from a Phoenix, Ash and TanStack Start application. Experimental; released as a Git tag, not on Hex.

- Independently named supervised pools with readiness handshakes.
- Streaming Plug proxy with backend route passthrough and trace propagation.
- Bounded admission, monitored request reservations, drain and resume.
- Health probes, restart backoff, and direct-child process cleanup.
- Runtime telemetry and real Node integration tests.
- Guides in `docs/`: purpose, setup with Phoenix, Ash and TanStack Start, internals, operations and reference.
- Setup examples for shared SSR/browser loaders, the trusted public origin and the tested Nitro build.
- Context and results for the catalogue's deployed navigation CPU measurement.
- `port` pool option: proxy to a server Frontman doesn't run, such as the Vite dev server.
- The proxy sets `X-Forwarded-Host` from the `Host` header, keeping a non-default port.
- `mix frontman.package`: builds the frontend with a pinned Node, verified against Node's published
  SHA-256 and cached between runs, and copies the `node` binary and the build into `priv` for the
  release. Configured through `config :frontman, :package`.
- Opt-in page cache: the pool's `cache` option stores responses Node marks with `x-frontman-cache`,
  keyed on host, path and query string. Concurrent misses render once, with optional
  stale-while-revalidate, ETag and `304` answers, `Frontman.invalidate/2`, size bounds, telemetry
  and counters in `Frontman.status/1`. Pools with `port` ignore it. Off unless configured.
- Page cache `debug` option: renders marked pages requested with cookies again without them,
  stores the anonymous copy, and logs pages that differ or that carry the marker but can't be
  stored.
