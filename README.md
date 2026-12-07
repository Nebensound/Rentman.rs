# rentman-client

[![crates.io](https://img.shields.io/crates/v/rentman-client.svg)](https://crates.io/crates/rentman-client)
[![Released crate OpenAPI status](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2FNebensound%2Frentman-client%2Fapi-status%2Fapi-status.json&cacheSeconds=300)](https://github.com/Nebensound/rentman-client/actions/workflows/update-openapi.yml)

**Using the crate?** Start with [crates.io](https://crates.io/crates/rentman-client)
and the [end-user documentation and examples](https://docs.rs/rentman-client/latest/rentman_client/).
This README is the technical guide for contributors working on the crate.

The contract badge compares the **latest stable version published on crates.io**
with Rentman's published OpenAPI document during the daily update workflow:
green means identical JSON content (ignoring object key order and formatting),
orange means different, and grey means the check was unavailable. A difference
does not necessarily mean incompatibility, and a match is not a live API test.
The [status data](https://github.com/Nebensound/rentman-client/blob/api-status/api-status.json)
includes the checked version and UTC check time as a Unix timestamp; the badge reports that check,
not a continuous guarantee. Until the first workflow run publishes it, the
badge is unavailable.

## Independence and API access

This is an independent, unofficial project. It is not affiliated with,
developed by, sponsored by, or endorsed by Rentman. Its only integration
with Rentman is through Rentman's public API.

Calling the Rentman API with this client requires your own Rentman API key
(API token). Rentman makes API keys available to customers with a paid
subscription to its Software as a Service (SaaS). This project does not
provide API keys or include a Rentman subscription.

See [Rentman's API access instructions](https://support.rentman.io/hc/en-us/articles/360013767839-The-Rentman-API)
for how to generate your token in your Rentman account.

The hand-written client code favors small domain types, explicit API
boundaries, redacted secrets, retry handling, and rate limiting.

The public crate surface is Rentman-focused:

- `RentmanClient` owns authentication, retry handling, rate limiting, and async
  HTTP transport, and is the entry point to every resource (`client.crew()`).
- `resource` contains the collections and their operations (`List`, `Get`,
  `Create`, `Update`, `Delete`, `ListRequest`).
- `model` contains the item types (`Crew`), write payloads (`CrewPayload`),
  enums, and ID aliases (`CrewId`).
- `fields` contains the filter and sort constants, `projection!` and
  `projection_fields` the field selection.
- `Id<R>`, `Decimal`, `PageSize`, and the typed `Error`.

The resource layer is the only public API for Rentman data. The endpoint layer
(`src/endpoint.rs` and `src/endpoint/generated.rs`: one typed endpoint per
documented operation with its parameters, body, response, and error statuses)
and the response envelopes (`CollectionResponse`, `ItemResponse`) are the
crate-internal foundation the resources are built on; compile-fail doctests in
`src/resource.rs` keep them private. The checked-in Rentman OpenAPI definition
lives in `openapi/rentman-oas.json`; it is an internal contract source, not
the public abstraction.

Every documented operation is reachable through the resource layer (`src/resource.rs`): the generator groups
the documented paths into collections (`client.crew()`), nested collections
(`client.crew().appointments(id)`), and named actions
(`client.projects().set_client(id, &payload)`). Accessors are the snake_case
plural of the item type (`project_equipment_groups`, `time_registrations`;
`xtask/field-rules.toml` keeps `crew` and `equipment` singular). A
collection gets only the operation traits (`List`, `Get`, `Create`, `Update`,
`Delete`) that Rentman documents for it, so an undocumented operation does not
compile. All request logic is hand-written in `src/resource.rs`; the generated
`src/resource/generated.rs` contains only trait impls, accessors, and one
local-server test per operation that checks method and path.
`resource::REACHABLE_OPERATIONS` is compared with the OpenAPI document by a
contract test. `create` and actions are sent exactly once; `get`, `update`,
`delete` and every list page are retried.

Lists take typed filters and sorting built from the generated field
constants in `fields` (`src/fields.rs`, one module per resource):
`.filter(contact::COUNTRY.eq(ContactCountry::Gb))`,
`.filter(contact::DISTANCE.le(Decimal::from(300)))`,
`.filter(contact::FOLDER.is_some())`, `.filter(task_status::ORDER.in_range(2..5))`,
`.sort(contact::NAME.asc())`. The public operators use the names of Rust's
comparison methods (`eq`, `ne`, `lt`, `le`, `gt`, `ge`), `Option`-style null
checks (`is_none`, `is_some`), and Rust ranges; `src/filter.rs` translates them
into Rentman's `[neq]`, `[lte]`, `[gte]`, and `[isnull]` syntax. A `Filter`
holds one or more query conditions (a range yields up to two). A
`Field<R, V>` only accepts values of type `V` and only filters lists of `R`
(compile-fail doctests in `src/filter.rs`). Values are rendered as Rentman
expects them (checked live on 2026-10-21): booleans as `1`/`0` (Rentman
silently ignores `true`/`false`), IDs and links as the numeric ID, timestamps
as RFC 3339, enums as their documented text. Fields marked `GENERATED FIELD`
and the `custom` object get no constant; `fields::QUERYABLE_FIELDS` is
compared with the OpenAPI document by a contract test. Rentman carries filters
through `next_page_url`; with several sort fields only the first applies
across pages.

Projections select exactly the fields a struct declares:
`projection! { pub struct CrewName from Crew { id, firstname, email } }`
declares the struct by field names only; the field types come from the
generated projection markers in `projection_fields` and can be stricter than
the full model because explicitly selected fields must satisfy their documented
requirements. Markers carry the model's Rust field names (`rust_member` in
`xtask/src/openapi.rs`: snake_case, raw identifiers for keywords, so
`projection_fields::Crew::firstname`, `Contact::vat_code` for `VAT_code`,
`r#type` for `type`, and `revision` for `updateHash`); `ProjectionField::NAME`
keeps Rentman's name for `fields=` and decoding.
`all_as::<CrewName>()`, `first_as` and `get_as` send the selection as `fields=`;
the client omits automatically returned `updateHash` and adds `custom` when
needed for registry validation. An unknown field does not compile (compile-fail doctest in
`src/projection.rs`). It is a `macro_rules!` macro: the expansion decodes field
by field through the hand-written `ProjectedItem::take`, so consumers need no
serde dependency and link fields are read through the same adapters as the
models. Rentman always adds `id`, `created`, `modified`, and `updateHash` to a
selection; `custom` appears when the account defines custom fields. Projections
ignore fields they do not declare. When the client has a custom-field
registry, the resource layer requests `custom` and validates registered keys.

User-facing crate documentation lives in `crates-io.md`: it is published as
the crates.io README and included as the crate-level rustdoc, so its Rust
example is compile-checked by `cargo test --doc`. This README is the
contributor documentation and stays out of the published package.

The published guide covers initialization (including account-specific custom
fields), typed reads and writes, paging, errors, projections, and change
detection. Detailed `projection!` and resource-method examples live beside
their public APIs. Generated field documentation retains available OpenAPI
descriptions and explains the resolved Rust value, its wire identity, and
missing/null behavior separately for models, filters, and projections.
Write for crate consumers first: explain the Rust type, its meaning, and how
to use it before describing Rentman's wire format or schema identity. The
published guide and reference should contain the information needed for normal
use without consulting Rentman's API documentation: examples, available enum
values, payload requirements, validation rules, resource names, and limitations.
Do not infer business meanings when Rentman's description is absent.
Every public item has a compile-checked example: hand-written items carry
them in their rustdoc, and the generator emits one for each client accessor,
nested collection, named action, resource model, payload, and enum. Keep new
public API in that pattern. Rustfmt does not format Markdown or doc comments
on stable, so keep code in `crates-io.md` at four-space indentation by hand.
`src/model/resource_names.md` is generated with the models and included in
the public `model` module documentation; it maps response/request schemas,
Rust resource/payload names, collection paths, and client accessors. Keep
this derived file in the package and the OpenAPI update workflow's file lists.

Hand-written boundary types translate API formats into narrower types such as
`RentmanApiToken` and `Id<R>`. Every OpenAPI number in generated models,
payloads, and projections uses `Decimal`; its arbitrary-precision JSON Serde
integration reads and writes the exact number text without an `f64` conversion.
Values in the open `custom` fields object also use `Decimal`. A number with
more than 28 decimal places is rounded to 28 without a warning; a number whose
digits do not fit `Decimal`'s 96-bit mantissa, or an exponent beyond its scale,
is rejected. For response models, only the core fields `id`, `updateHash`, `created`, `modified`, and `creator` are
required. The first two are non-null; the last three may be null but their
keys must be present. Other declared response fields are optional because
Rentman omits them from field selections and some responses. Unknown response
fields are ignored and are not re-emitted when a model is serialized. Request
payloads still follow the OpenAPI request schema's required fields.

Custom-field definitions are account-specific. The `ExtraInputField` resource
exposes each field's ID, `type`, and `itemtype`, so callers can interpret
`custom_<id>` values at runtime. Enum definitions do not include their allowed
values; `CustomFields` therefore keeps values as open JSON-compatible data.
Register the fields used by the application when building the client; only
those keys are retained and validated, and each must be present in returned
`custom` data:

```rust
use rentman_client::{CustomFieldDefinition, CustomFieldRegistry, RentmanApiToken, RentmanClient, model};

let custom_fields = CustomFieldRegistry::new([
  CustomFieldDefinition::new::<model::Equipment>(8, model::ExtraInputFieldType::Text),
])?;
let client = RentmanClient::new(RentmanApiToken::new("token"))
  .with_custom_fields(custom_fields);
```

Every full resource model is a read snapshot with both `id: Id<R>` and
`revision: Revision<R>` (`updateHash` on the wire), not only an item ID.
Published guides and generated model docs explain this pair at the point of
use: identity stays the same across edits, while revision marks the observed
state. Compare revisions for the same item ID, retain them with stored objects,
and do not imply ordered versions, automatic local tracking, or conditional
writes. Payloads and bare IDs are not read snapshots; custom projections carry
only declared fields. `client.equipment().list().revisions().await?` reads a paginated
ID-to-revision snapshot without loading full item bodies; compare snapshots
with `changes_since`.

`create` and `update` return a full resource. If a write response omits fields,
the client follows it with the resource's GET endpoint. If that GET fails after
a successful write, the error outcome is `Applied`. `create_as` and `update_as`
return only the requested projection and fetch only when selected fields are
missing from the write response.

IDs are typed by their resource: `Id<R>` (`src/id.rs`) is used for an item's
own `id` and for every link to it, with a generated alias per resource
(`CrewId = Id<Crew>`, `InvoiceId = Id<Invoice>`, ...). An `id` field is a
number on the wire and a link field a path such as `/crew/12`; the generator
types each link field from its documented example and attaches a serde
adapter, so reading a link to the wrong collection fails. Integer ID fields
without such an example (for example `template` or the IDs of the
`:setClient` actions) are typed through `xtask/schema-names.toml`,
and the generator refuses an `ID of ...` field that is missing there.
Polymorphic `item` fields, whose collection is named by `itemtype`, are an
`ItemId`. Errors name the affected item as a `ResourceRef` (`/payments/7`).
Write payloads with required fields get a generated `new` taking exactly those
fields; payloads without required fields implement `Default`.

## Update the API contract

```bash
cargo xtask update-openapi
cargo test --workspace --locked
```

`update-openapi` is the normal path: it downloads the current document and
regenerates every group. `fetch-openapi` and `generate-openapi` are optional
commands for separating those steps; `generate-openapi` uses the checked-in
document without network access, and `--only` accepts `models`, `endpoints`,
`resources`, `fields`, `projections`, or `tests`. The `tests` group includes the
resource HTTP tests, live sweep, and generated contract tests. Each command
prints a short status for its current phase.

The `Update OpenAPI` workflow runs daily at 05:37 UTC and can also be started
manually in GitHub Actions. It runs `cargo xtask update-openapi` on the default
branch and, when the contract changes, creates or updates a pull request from
the fixed `automation/update-openapi` branch. An open update PR is reused;
unchanged generated files do not cause another commit or CI run. Keep this
branch reserved for automation.

After refreshing the contract, the same workflow runs
`cargo xtask api-status`. It downloads the latest
stable crates.io package and compares its packaged OpenAPI fixture with the
freshly downloaded document, rather than comparing the repository head or a
release tag. Missing packages, missing fixtures, or failed downloads produce
an unavailable status. A failed refresh also publishes an unavailable status
instead of comparing a stale local fixture. The Shields endpoint JSON is
published to `api-status.json` on the reserved `api-status` branch using
`GITHUB_TOKEN`, independently of whether an update PR is needed. Do not use
that branch for development. Publication failures fail the workflow; inspect
the status timestamp if a scheduled run fails before it can publish.

The workflow uses the built-in `GITHUB_TOKEN`; no additional secret is needed.
Under **Settings > Actions > General > Workflow permissions**, enable
**Allow GitHub Actions to create and approve pull requests** (organization
policy must also allow it). The workflow only creates PRs; it does not approve
or merge them. Pull requests and pushes made with that token start no workflow,
so the updater dispatches the pipeline's caller, `nebensound.yml`, for the
update branch after creating or updating a PR. That run checks the branch head
with every check of [Checks](#checks), without a version or a build, and its
`nebensound / Check` must pass before the PR is merged. A failed download or
generation fails the update workflow without publishing a partial update.

When Rentman adds, removes, or renames endpoints, fields, schemas, enum values,
request bodies, response types, or error status codes, the contract tests fail
until the generated contract is updated and reviewed.

Generated models carry resource names, not schema names: a response schema
drops its suffix (`CrewResponse` → `Crew`) and a request schema becomes a
write payload (`CrewRequest` → `CrewPayload`); generated enums follow the new
type name (`CrewCountry`). Schemas whose name does not match their collection
are mapped in `xtask/schema-names.toml` (`FactuurResponse` →
`Invoice`, `CrewRateResponse` → `Rate` for `/rates`, `CrewRatesResponse` →
`CrewRate` for `/crewrates`, `QuotationResponse` → `Quote`, `LedgerResponse`
→ `LedgerCode`, ...). `model::SCHEMA_TYPES` lists every schema with its Rust
type; the contract tests require exactly one type per schema. Endpoint
metadata (`EndpointRequestSpec`, `EndpointResponseSpec`) and the override
tables keep the OpenAPI schema names.

Where live API payloads contradict the documented schema, the generator applies
deliberate, documented overrides for response models (see
`xtask/response-overrides.toml`) — for example fields that
are documented as strings but returned as integers, documented-required fields
that collection responses omit, and documented non-nullable fields that return
null. Request models always keep the documented types. The live API tests
guard these overrides against future drift.

`xtask/schema-names.toml`, `xtask/response-overrides.toml`, and
`xtask/field-rules.toml` contain the generator's explicit schema mappings,
observed response deviations, and field classification rules. The generator
validates schema- and field-specific entries against the OpenAPI fixture and
fails on stale or misspelled entries.

## Checks

The repository is checked by the organization's central
[pipeline](https://github.com/Nebensound/pipeline), which
`.github/workflows/nebensound.yml` calls on every pull request and every push
to `main`. `.nebensound/repo.toml` declares what it runs, and
`nebensound / Check` sums up every job of it:

- The reading checks of every Markdown, TOML, YAML and JSON file, and of
  `.env.example`: formatting, linting and links.
- The Rust check over the workspace, `xtask` included: formatting, the
  dependency policy (sources, licences and advisories), Clippy with
  `-D warnings`, tests and documentation tests with all and with no default
  features,
  `cargo doc` with warnings denied, a release build, a build with the minimum
  supported Rust version (`rust-version` in `Cargo.toml`, currently 1.88), the
  [coverage gate](#coverage), and the package built and tested from its own
  contents outside the source tree.
- `cargo xtask check --all`, this repository's own check, with the toolchain
  `xtask/rust-toolchain.toml` pins: it regenerates every generated file from
  the checked-in OpenAPI document, without downloading anything, and fails
  when one of them then differs.
- The build of the crate's package, on pull requests and on `main`.

The released tool of the pipeline, `nebensound-repo` (from its
[releases](https://github.com/Nebensound/pipeline/releases), the version the
caller pins), runs the same checks locally:

```bash
nebensound-repo check
nebensound-repo run rust .
nebensound-repo run markdown .   # and toml, yaml, json
cargo xtask check --all
```

For a quick round, plain Cargo:

```bash
cargo fmt --all -- --check
cargo clippy --workspace --locked --all-targets -- -D warnings
cargo test --workspace --locked
env RUSTDOCFLAGS=-Dwarnings cargo doc --workspace --locked --no-deps
```

The release-contract badge command is part of the Rust `xtask` and uses the
system `tar` to read the released package. Its offline tests are included in
the workspace tests and can also be run on their own:

```bash
cargo test -p xtask --locked api_status
```

Live API tests call the real Rentman API. They are ignored by default, but a
normal `cargo test` automatically runs them when `RENTMAN_API_TOKEN` is set in
the environment or in a `.env` file in the crate root. Generate the token in
Rentman under Configuration → Integrations; `.env` is git-ignored and must
never be committed:

```bash
cp .env.example .env   # then fill in RENTMAN_API_TOKEN
cargo test
```

A token already set in the environment takes precedence over `.env`, even
when it is empty (an empty or whitespace-only token disables automatic live
tests). Only the crate-root `.env` is loaded, not files in parent directories.
Live tests still load `.env` for optional settings when an environment token is
present. If loading fails, they issue a sanitized warning and continue with that
token; without an environment token, a loading failure is fatal.
Cargo rebuilds the test binary when token availability changes. Without a token, the
live tests remain ignored and regular `cargo test` does not call the API. The
pipeline's checks do not receive the token; live tests remain in the separate,
non-blocking workflow below.

The generated first-item smoke test exists for every top-level collection. To
also run generated `all()` tests that read every page from every documented
top-level collection, set `RENTMAN_LIVE_FULL_COLLECTIONS=1` in the environment
or crate-root `.env` before running `cargo test --test live_api`. This can issue
many requests on large accounts; the switch is opt-in and Cargo rebuilds the
test binary when it changes.

The build script deliberately watches `.env` even when the file is absent.
Cargo then reruns the build script on each invocation and may rebuild dependent
targets unnecessarily, including in CI where tokens come from environment
variables rather than a `.env` file. We accept this performance cost so that
creating, changing, or removing `.env` refreshes live-test selection on the next
Cargo invocation without a manual clean. This is an incremental-build cost,
not a background file watcher or a change to which tests should run.
A lowest-priority follow-up tracks an optimization that preserves automatic
detection: [#61](https://github.com/Nebensound/rentman-client/issues/61).

Live tests only read, with one opt-in exception: when
`RENTMAN_LIVE_WRITE_EQUIPMENT_ID` names a dedicated, non-archived test
equipment item, a test reads its prices through a projection, writes the current price back
unchanged through `client.equipment().update(...)`, and checks against the
stored JSON text that no price field changed. Without the variable nothing is written.
Payments are not covered, because a created payment cannot be undone without
side effects; that needs a dedicated Rentman test account. In CI the
`live-api` workflow reads the ID from the optional `RENTMAN_LIVE_WRITE_EQUIPMENT_ID`
repository variable (a variable, not a secret, because the ID is not
confidential).

Every documented top-level collection has its own generated test in
`tests/live/generated_sweep.rs`: each reads the first item through the
resource layer (`client.crew().list().first(1)`) and fails individually when
the live payload no longer matches the typed models — this catches drift between Rentman's documentation and the
real API per endpoint. All tests share one client so the built-in rate limiter
applies across the parallel test threads. The tests are regenerated with
`cargo xtask generate-openapi --only tests` together with the contract files. The
live tests run in the non-blocking `live-api` workflow (manual dispatch plus a
weekly schedule) using the `RENTMAN_API_TOKEN` repository secret.

### Coverage

The pipeline's coverage gate is 100% of regions, lines and functions of the
whole workspace, `xtask` included, as `cargo llvm-cov` counts them by default
on nightly. Test modules carry `#[cfg_attr(coverage_nightly, coverage(off))]`,
so test code is not counted. To measure it locally:

```bash
cargo +nightly llvm-cov --workspace --locked \
  --fail-under-regions 100 \
  --fail-under-lines 100 \
  --fail-under-functions 100
```

## Migrating to the resource layer

The resource layer replaces the endpoint API (`client.endpoint::<E>()`,
`RentmanEndpointRequest`, `CollectionResponse`, `ItemResponse`) and the
hand-written helpers. Their equivalents:

```rust,ignore
use rentman_client::{PageSize, fields::equipment, model, projection};

// all_active_equipment(): a typed filter and a projection of the price fields.
projection! {
    pub struct EquipmentPrices from Equipment { id, price, list_price, subrental_costs }
}
let active: Vec<EquipmentPrices> = client
    .equipment()
    .list()
    .filter(equipment::IN_ARCHIVE.eq(false))
    .page_size(PageSize::MAX)
    .all_as()
    .await?;

// update_equipment_prices(id, &payload): `update` with the generated payload
// (only the fields that are set are sent; PUT is retried).
let payload = model::EquipmentPayload { price: Some(amount), ..Default::default() };
client.equipment().update(equipment_id, &payload).await?;

// all_invoices() / all_payments_by_invoice(): projections; group as needed.
projection! { pub struct InvoiceRow from Invoice { id, number, is_paid, price_invat } }
projection! { pub struct PaymentRow from Payment { id, invoice, moment, amount, description } }
let invoices: Vec<InvoiceRow> = client.invoices().list().all_as().await?;
let mut payments: std::collections::HashMap<model::InvoiceId, Vec<PaymentRow>> = Default::default();
for payment in client.payments().list().all_as::<PaymentRow>().await? {
    payments.entry(payment.invoice).or_default().push(payment);
}

// update_payment(id, &payload) / create_payment(invoice, &payload): `update`,
// and the nested `create`, which is sent exactly once.
client.payments().update(payment_id, &payment_payload).await?;
client.invoices().payments(invoice_id).create(&payment_payload).await?;
```

## Releasing

Every merge into `main` is a release of the crate. The pipeline derives the
version from the history and from nothing else: no manifest carries a version
(`Cargo.toml` has none, and `Cargo.lock` holds `0.0.0` for the crate), and
nobody sets one or pushes a tag by hand. Each run writes the version into its
own checkout before it builds, and never commits it; on a pull request the
packaged crate carries the version its merge would get, with `-pr.<number>`
behind it.

A pull request is squash-merged, so its title, a
[Conventional Commit](https://www.conventionalcommits.org/en/v1.0.0/), decides
the release. Below `1.0.0`, a breaking change (`!` after the type, or a
`BREAKING CHANGE:` footer) raises the minor version, since a minor step is
already breaking under Cargo's rules for `0.x`; everything else, `feat`
included, raises the patch version. No title leads to `1.0.0`: that step is
`minimum-version` in `.nebensound/repo.toml`. Every merge touches the crate,
also one that changes only documentation, so changes meant to become one
version are collected in one pull request, or in a branch that is merged once.

On `main` the pipeline builds and tests the package, tags the commit
`vX.Y.Z`, creates the GitHub release with notes generated from the titles of
the pull requests, and uploads the very package it built to crates.io. The
upload uses a short-lived token of crates.io's Trusted Publishing, in the
environment `stable`; the repository holds no token for crates.io.

## Coding Guidelines

Every change follows Nebensound's
[coding guidelines](https://github.com/Nebensound/coding-guidelines). The rules
every change is held to stand in [`AGENTS.md`](AGENTS.md): those guidelines,
and what this repository adds to them.

A deliberate deviation from one of them is documented here, with its
rationale, its risk and a linked follow-up issue. Open deviations are tracked
in [#14](https://github.com/Nebensound/rentman-client/issues/14).
