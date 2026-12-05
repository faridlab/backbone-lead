# Metaphor Domain Module

A library crate that owns one business domain and is composed into a backend service. Most of
`src/` and `migrations/` is generated from `schema/models/*.model.yaml`.

## Rules

- Change an entity in its model YAML first, then regenerate with `metaphor schema schema generate`.
  Never edit a generated file: regeneration writes it whole.
- Hand code lives in `<name>.ext.rs` beside the generated file (`mod.ext.rs` for a directory,
  `lib.ext.rs` for the module struct and builder, ADR-0031). A wholly hand-written file is listed
  under `user_owned:` in `metaphor.codegen.yaml`.
- Business rules belong in services or the domain layer, never in HTTP handlers.
- A released migration is never edited: add a new timestamped `.up.sql` / `.down.sql` pair.
- Never edit another module's schema. A dependency on a sibling module needs a line in
  backbone-framework's `scripts/module-deps.allow`.
- Name entities and fields in the domain's own words; explain a term in the model YAML's header comment.
- Releasing is: bump `version` in `Cargo.toml` and merge; CI publishes to crates.io. Leave the
  version alone otherwise.

CI (`.github/workflows/crate-release.yml`, calling the shared backbone-framework workflow) checks the
build, library tests, the schema rule ratchet, the module dependency allowlist and the Rust
quality ratchet (fmt, clippy, `schema doctor` / `undeclared`).

<!-- rust-rules:start (full text: metaphora docs/handbook/rust-rules.md) -->
## Rust rules (NS01 to NS12)

Every Rust change follows NS01 to NS12 (types carry meaning, never panic on input, typed errors,
designed ownership, contained unsafe, pure core, structure, naming, reuse, dependencies, proof,
the CI gate). Full text: [`docs/handbook/rust-rules.md`](https://github.com/faridlab/metaphora/blob/main/docs/handbook/rust-rules.md)
in metaphora. Cite the code (for example `NS04`) in reviews and commits.
<!-- rust-rules:end -->
