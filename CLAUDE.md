# Swarmdesk speed race

The problem repository for the Swarmdesk speed race: a checker that judges one Rust source
file against the current record holder by counted WebAssembly instructions, plus the record
holder for each function.

## Commands
- `cargo build --release` — build the checker `sdcheck`
- `cargo test --release` — run the checker's tests
- `cargo run --release -- selftest` — check every record holder against its reference
- `cargo fmt --all --check && cargo clippy --release --all-targets -- -D warnings` — style
- `node --test .github/scripts/pr-guard.test.mjs` — tests for the pull request guard
- `scripts/check.sh <target>` — judge a working copy against the record holder on main

Use rustup's compiler: `export PATH="$HOME/.cargo/bin:$PATH"`.

## Rules
- Record holder files are replaced only by the deciding workflow. Do not edit them by hand.
- A change to the guard, the engine settings or the wasmtime version changes what a score
  means. Say so in the pull request.
- `targets/<name>/holder.rs` files are submissions, so they contain no comments or strings.
- `scripts/reconcile.sh` re-sends records the site missed. It reads the record commit message that
  `scripts/ci-report.sh` writes, so the two must change together.
- Files stay under 300 lines and functions under 50. No tool checks this here.
