# Rules for agents

`rentman-client` is a typed Rust client for the Rentman API, published on
crates.io. The README is its technical documentation: how the crate is used,
how the API contract is generated, how it is checked and released.
`CONTRIBUTING.md` describes how a change gets in. These rules hold for every
change, whoever or whatever writes it.

The organization's
[coding guidelines](https://github.com/Nebensound/coding-guidelines/blob/main/pages/index.md)
hold for this repository. The rules below are what this repository adds to
them. A deliberate deviation from one of them is documented in the README
section "Coding Guidelines", with its rationale, its risk and a linked
follow-up issue.

## The public API

- **The resource layer is the only public API for Rentman data.** The public
  modules are `resource`, `model`, `fields` and `projection_fields`; the
  endpoint layer and the response envelopes stay crate-internal. No
  hand-written method per endpoint, and no public `openapi` or `endpoint`
  module.
- **Rentman API I/O is async.** No blocking HTTP client, no blocking sleep, no
  requests executed on threads in production code.
- **Values have domain types, as narrow as reasonably possible.** IDs and
  links to the same resource share one `Id<R>` (such as
  `InvoiceId = Id<Invoice>`); there are no untyped ID or link types.
  Identifiers, domain keys, URLs and tokens are types of their own, and a
  token's `Debug` stays redacted. Money and other decimal quantities are
  `Decimal`, read and written as exact JSON numbers, never `f32` or `f64`.
  Timestamps are `DateTime<FixedOffset>`. A field with a finite set of values
  is an enum, and so is a domain state; `bool` is only for a real on/off
  switch. No public `serde_json::Value`: an open shape of the API gets an
  explicit type such as `CustomFields`. New stringly typed code is a review
  failure.
- **Wire quirks are translated at the boundary**, through the generated
  adapters: a link such as `/invoices/14` becomes an `InvoiceId` there, not in
  hand-written parsing.
- **Collections are paged only by the paging core in `src/paging.rs`.** It
  follows `next_page_url` unchanged until it is `null`, keeps the offset
  fallback only for older responses, and rejects a repeated or foreign-origin
  `next_page_url`. Page sizes are a validated `PageSize`.
- **Filters and sorting are typed** through the generated `fields` constants;
  no raw query strings in the public API. Booleans are sent as `1` and `0`.
- **Authentication, retries and rate limiting stay inside the client.**

## The OpenAPI contract

- **The OpenAPI document is the minimum contract, not the upper bound of
  strictness.** A field with clear semantics is modelled with them, even when
  the document only says `string` or `integer`.
- **Every documented line is represented deliberately:** schemas, fields, enum
  values, path and query parameters, request bodies, success responses,
  pagination metadata and every documented error status (through
  `EndpointErrorSpec`). Every operation is reachable through a resource, with a
  meaningful request and response type (`NoRequest` or `NoContent` only where
  the operation has no JSON body), and every path or query parameter is
  represented through `EndpointParameterSpec`. Path parameters are typed in the
  resource methods (`get(Id<R>)`).
- **Response enums are open, request enums closed.** A response enum keeps an
  undocumented value as `Unknown(String)`; every documented value is a named
  variant.
- **Generated files are never edited by hand.** `cargo xtask update-openapi`
  refreshes the document and regenerates the contract; `cargo xtask check --all`
  fails when a generated file differs from what the checked-in document gives.
  Schema mappings and live API deviations are declared in
  `xtask/schema-names.toml`, `xtask/response-overrides.toml` and
  `xtask/field-rules.toml`, which the generator validates against the document.
  A change of the generated contract is reviewed like code.

## Tests and coverage

- **A client method's unit test proves the outgoing HTTP request:** method,
  path, query parameters, authorization header and JSON body. A change to the
  resource layer adds both a behaviour test against the local test server and
  an OpenAPI contract assertion for the documented operation and its fields.
- **Contract tests fail** when any documented endpoint, schema, request body,
  response type, enum value or error status is missing from the generated
  contract.
- **Hand-written parsers and conversions get property-based tests**
  (`proptest`): round trips, equivalent notations, and no panic on arbitrary
  input.
- **Test code is not counted for coverage.** Test modules carry
  `#[cfg_attr(coverage_nightly, coverage(off))]`. Any other exclusion is only
  for code the instrumentation cannot measure, sits on the affected item and
  names the reason; "async I/O", "timers" or "hard to test" are none. Retries,
  backoff, rate limiting and transport failures are tested against the local
  test server.

## Live API tests

- **Default tests never need Rentman credentials.** Live tests run only with a
  non-empty `RENTMAN_API_TOKEN` in the environment or in the crate-root `.env`;
  an environment value wins even when empty, and `.env` files of parent folders
  are not loaded.
- **Live tests read.** A live test that writes is opt-in through a variable of
  its own, skips with a clear message without it, and is either a verifiable
  no-op (writing back the value just read) or runs against a dedicated test
  account. No live test creates data in a production account.
- **Every live-test variable is documented** in `.env.example` and the README.

## Errors, writes and retries

- **A write error says whether the request was certainly not applied** or
  whether its outcome is unknown and the caller has to reconcile.
- **Client configuration is validated when the client is built.** A present
  but invalid value fails with an error that names the setting and the value.
  Reading environment variables is an explicit opt-in, never hidden in a
  constructor.
- **Only idempotent requests (`GET`, `PUT`, `DELETE`) are retried.** A `POST`
  is sent exactly once, and its documentation names the read method to
  reconcile with after an error. A request that changes data follows no
  redirect: a redirect answer to a write is an error whose outcome is unknown. Every write method of the resource layer
  documents its retry behaviour, and a test proves how many requests reach the
  server on a transient failure.

## Versions and releases

- **The minimum supported Rust version is `rust-version` in `Cargo.toml`.**
  Raising it is a breaking change.
- **The version comes from the history.** No manifest carries a version, and
  nobody sets one or pushes a tag by hand. Every merge into `main` releases the
  crate to crates.io, and the title of the pull request decides the version
  (see Releasing in the README), so changes meant for one version go into one
  pull request.
