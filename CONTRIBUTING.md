# Contributing

Thank you for looking at Entros.

**Do not report security problems here.** Read [SECURITY.md](SECURITY.md) first.

## Before you start

Changes in this repository maintain the published Solana devnet program interfaces. Keep existing clients compatible.
Discuss changes to a public interface before editing.

## Pull requests

Open your pull request against `develop`. `main` is the release branch.

Keep one logical change per pull request. A smaller pull request gets reviewed sooner
and is easier to reason about against on-chain state.

Say what changed and how to test it. Commit style and branch naming are yours to
choose.

## Before you open a pull request

Run the checks for the language you touched.

**Rust**

```bash
cargo fmt --all -- --check
cargo clippy --workspace --all-targets --all-features --locked -- -D warnings
cargo test --workspace --all-features --locked
```

**TypeScript**

Generate the Anchor types before TypeScript checks in a clean checkout.

```bash
npm ci
anchor build
npm run typecheck
```

**Anchor programs**

```bash
anchor build --no-idl -- -- --locked
anchor build
npm run test:localnet
npm run test:litesvm
```

A pull request that fails any of these will not be merged.

## Standards we hold

- No `unwrap()` in production Rust paths. Handle the error.
- No `any` and no `@ts-ignore` in TypeScript. Strict mode stays on.
- Every Anchor instruction validates every account it receives.
- Program state lives in Program Derived Addresses, never raw keypair accounts.
- Never commit a keypair, a `.env` file, a build artifact or `node_modules/`.

## Verification data

Use fixtures for tests and examples. Keep credentials and user evidence out of reports and repository files.
Review the maintained [browser verification notice](https://entros.io/privacy) for data handling details.

## Licence

By contributing you agree that your contribution is licensed under the same terms as
this repository.
