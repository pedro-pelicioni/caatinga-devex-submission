# Caatinga friction log

Everything here was hit first-hand on 13 December 2026 while setting up the Caatinga monorepo, running `ctg` from source against small scratch projects, and contributing fixes.

Environment: macOS (arm64), Node 22.22.3, pnpm 9.15.4 via corepack, Stellar CLI 30.0.1, rustc 1.100.0, Caatinga `main` at `934efd0` (3.16.0).

| # | Area | Severity | Status |
|---|------|----------|--------|
| 1 | `ctg build` | High | Fixed in [PR #419](https://github.com/Dione-b/caatinga/pull/419) ([issue #418](https://github.com/Dione-b/caatinga/issues/418)) |
| 2 | Error output | Medium | Fixed in [PR #417](https://github.com/Dione-b/caatinga/pull/417) ([issue #416](https://github.com/Dione-b/caatinga/issues/416)) |
| 3 | `ctg doctor` | Medium | Not fixed, suggestion below |
| 4 | `ctg doctor` | Low | Fixed in [PR #421](https://github.com/Dione-b/caatinga/pull/421) ([issue #420](https://github.com/Dione-b/caatinga/issues/420)) |
| 5 | Version warning | Low | Not fixed, suggestion below |
| 6 | Error output | Low | Not fixed, suggestion below |
| 7 | `ctg deploy` | Low | Not fixed, suggestion below |
| 8 | `ctg build`, `ctg --help` | Medium | Fixed in [PR #423](https://github.com/Dione-b/caatinga/pull/423) ([issue #422](https://github.com/Dione-b/caatinga/issues/422)) |
| 9 | `ctg zk prove`, `ctg zk invoke` | Medium | Fixed in [PR #424](https://github.com/Dione-b/caatinga/pull/424) (maintainer [issue #327](https://github.com/Dione-b/caatinga/issues/327)) |

## 1. A typo in a contract is reported as "Rust wasm target is missing"

**What we did.** Took the counter contract from the `react-vite-counter` template, returned `cont` instead of `count` in `get()`, and ran `ctg build counter`.

**What happened.**

```text
  ✖ Error
  Required Rust wasm target "wasm32v1-none" is missing.

  Code: CAATINGA_RUST_TARGET_NOT_FOUND

  Hint: Run `rustup target add wasm32v1-none` and retry.
```

The target was installed (`rustup target list --installed`), and `ctg doctor` printed `✓ wasm32v1-none target installed`. Running the hint changed nothing. The compiler error (``cannot find value `cont` in this scope``) was not shown anywhere; we only found it by running `stellar contract build` by hand.

**Why.** `isMissingRustWasmTargetError` looks for the target name and for wording such as `not found` anywhere in the build output. Stellar CLI echoes the cargo command (`--target=wasm32v1-none`) on every build, and rustc says `not found in this scope` for any undefined name.

**Impact.** A beginner's most common mistake leads to a wrong diagnosis and a fix that does nothing. Two Caatinga commands contradict each other.

**Fix.** PR #419: the name and the wording must be on the same line. Compile errors now surface as `CAATINGA_BUILD_FAILED` with the compiler output.

## 2. The command printed in `Command failed:` cannot be pasted into a shell

**What we did.** Ran `ctg invoke counter.increment --network testnet --source <identity>` with an unreachable RPC, then followed the docs ("Re-run the printed command directly for full diagnostics") and pasted the printed command.

**What happened.**

```text
  Command failed: stellar contract invoke --id CDLZ...CYSC ... --network-passphrase Test SDF Network ; September 2015 -- increment
```

```text
error: unexpected argument 'SDF' found
zsh:1: command not found: September
```

**Why.** `runCommand` joins the arguments with spaces. Every network passphrase has spaces and a `;`.

**Impact.** Following the documented recovery step produces a second, unrelated error, and the shell runs the text after `;` as another command.

**Fix.** PR #417: arguments are shell-quoted for display (`--network-passphrase 'Test SDF Network ; September 2015'`). The pasted command now reaches the real error.

## 3. `ctg doctor` reports "Status: ready" when the network RPC is unreachable

**What we did.** Pointed `networks.testnet.rpcUrl` at a closed port and ran `ctg doctor --network testnet --source <identity>`.

**What happened.** `✓ network testnet found`, `Status: ready`. The next `ctg invoke` failed with `client error (Connect)`.

**Why.** Doctor checks that the network exists in the config. It has no check that the RPC answers.

**Suggestion.** Add an RPC reachability check (a `getHealth` or `getNetwork` call with a short timeout) and compare the passphrase the RPC reports with the configured one. Report it as a warning by default and as a failure under `--strict`.

## 4. `ctg doctor` rows carry two markers and no color difference

**What happened.** Every row is printed through `logger.info`, so a passing check reads `ℹ ✓ Node.js 22.22.3` and a warning reads `ℹ   ! STELLAR_CLI_UNTESTED_VERSION: ...`. Pass, warning and plain information are all blue `ℹ` lines.

**Impact.** The one line that needs attention does not stand out in a list of about fifteen.

**Fix.** PR #421: check rows are printed without the `ℹ` prefix, with a green `✓`, yellow `!` (passed with warnings) or red `✗`.

## 5. The "newer than last-tested" warning tells users to do a maintainer task

**What happened.** With Stellar CLI 30.0.1, every command prints:

```text
Warning: Stellar CLI 30.0.1 is newer than the last-tested 28.0.0; proceeding without compatibility guarantees.
  Pin Stellar CLI to the last-tested version, or update Caatinga after re-running the parser fixtures.
```

"Re-running the parser fixtures" is something a Caatinga maintainer does, not a user. In `ctg doctor` the same warning appears twice: once as this raw `Warning:` block and once as a diagnostic row. In `ctg deploy` it is printed in the middle of the deploy summary, unstyled.

**Suggestion.** Reword the remediation for users ("install Stellar CLI 28.x, or check for a newer Caatinga release"), print it once per run, and style it like other warnings.

## 6. Multi-line hints are only indented on the first line

**What happened.** When a build fails, the hint is the compiler output. Only the first line sits under `Hint:`; the rest starts at column 0 inside the error block, so the block's left edge is lost and the hint reads as separate output.

**Suggestion.** Indent every hint line to the same column in `printError`.

## 7. A missing `--source` is a bare parser error

**What happened.** `ctg deploy --network testnet` prints `error: required option '-s, --source <source>' not specified` with no error block, no `Code:` line and no pointer to how to create an identity.

**Suggestion.** Catch it and print the usual block with a hint such as `stellar keys generate alice --fund --network testnet`, as other Caatinga hints already do.

## 8. `ctg build` is silent while it compiles, and `ctg --help` has no starting point

**What we did.** Removed the counter contract's build output (`cargo clean`) and ran `ctg build counter`; then ran `ctg --help` as a first-time user would.

**What happened.** Nothing was printed for the whole compile. Caatinga captures the output of `stellar contract build`, so the terminal stayed blank until the success line, with no hint of how long it took. A first build compiles every Rust dependency and can take minutes, which looks like a hang to someone new. `ctg --help` listed about 25 commands in one plain style, and nothing in it said which four commands make up a first project.

**Impact.** A new developer cannot tell a slow build from a stuck one, and has to leave the terminal for the docs to know where to start.

**Fix.** PR #423: `ctg build` prints `› Building counter…` before each build (numbered when building several), says that a first build can take a few minutes when the WASM is not on disk yet, and ends with the time taken (`✔ Contract built: counter (13.0s)` on our cold build). `ctg --help` gets bold headings, colored domain and command names, and a numbered Quick start (`init` → `doctor` → `build` → `deploy`).

## 9. ZK steps run out of order fail with a raw `ENOENT`

**What we did.** Scaffolded a circuit with `ctg zk init` and ran `ctg zk invoke --source alice` before `build` and `prove`, as someone skipping a step would. This is the maintainer's open issue #327; we reproduced it on `main` before fixing it.

**What happened.** After the network pre-flight, the command failed with `ENOENT: no such file or directory, open '<project>/.artifacts/zk/main/proof.json'` and `Code: CAATINGA_UNEXPECTED_ERROR`, with no hint. `ctg zk build nope` (unknown circuit) was also `CAATINGA_UNEXPECTED_ERROR`.

**Impact.** The error names a file, not the command that creates it, and the code says "unexpected", so a new user does not know the flow has an order.

**Fix.** PR #424: `prove` and `invoke` check their inputs first and fail with `CAATINGA_ARTIFACT_NOT_FOUND` and ``Hint: Run `ctg zk build main`, then `ctg zk prove main` first.``; an unknown circuit fails with `CAATINGA_INVALID_CONFIG` and lists the configured circuits.

## What worked well

- `corepack` picked the pinned pnpm 9.15.4 inside the repo although the machine's global pnpm is 11; `pnpm install --frozen-lockfile`, `pnpm build` and the full test suite passed on the first try.
- `AGENTS.md`, the PR template and `docs/internal/release/error-code-policy.md` made it clear what counts as a public contract (error codes) and what is a patch (message text).
- Colocated tests with realistic fixtures made it easy to add a regression test from real tool output.
