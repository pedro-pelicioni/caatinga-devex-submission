# Caatinga DevEx bounty submission

Submission for the **Caatinga Developer Experience (DevEx)** bounty (Caatinga Bounties, GrantFox), team **Irug Le**.

We set up the Caatinga monorepo, used `ctg` from source the way a new developer would, wrote down what got in the way, and fixed the three problems that cost the most.

| | |
|---|---|
| Demo video | _link added after upload_ |
| Friction log | [friction-log.md](./friction-log.md) |
| Fork | https://github.com/pedro-pelicioni/caatinga |

## Pull requests

| PR | Issue | What it fixes |
|----|-------|---------------|
| [#419 fix(core): stop reporting compile errors as a missing Rust wasm target](https://github.com/Dione-b/caatinga/pull/419) | [#418](https://github.com/Dione-b/caatinga/issues/418) | A typo in a contract made `ctg build` say the wasm target was missing and hide the compiler error. |
| [#417 fix(core): print failed commands in a form that can be pasted into a shell](https://github.com/Dione-b/caatinga/pull/417) | [#416](https://github.com/Dione-b/caatinga/issues/416) | The command in `Command failed: ...` broke when pasted, because the network passphrase was not quoted. |
| [#421 feat(cli): print ctg doctor checks as a colored checklist](https://github.com/Dione-b/caatinga/pull/421) | [#420](https://github.com/Dione-b/caatinga/issues/420) | Every `ctg doctor` row looked the same (blue `ℹ`), so the failing check did not stand out and checks with warnings showed `✓`. |

All three issues were found and reproduced first-hand (friction log items 1, 2 and 4). Each PR has colocated tests, a docs update, a changeset, and passes `pnpm test`, `pnpm typecheck`, `pnpm lint`, `pnpm format:check` and `pnpm check:obfuscation`.

## Technical summary

### PR #419: compile errors reported as a missing wasm target

**Problem.** `isMissingRustWasmTargetError` decided that the Rust target was missing when the build output contained the target name and, anywhere else, wording such as `not found`. Stellar CLI echoes the cargo command (`--target=wasm32v1-none`) on every build, and rustc prints `not found in this scope` for any undefined name. So a one-letter typo produced `CAATINGA_RUST_TARGET_NOT_FOUND` with a `rustup target add` hint, while `ctg doctor` reported the target as installed. The compiler error was never shown.

**Decision.** Require the target name and the missing-target wording on the same line. This keeps every real missing-target message matching and lets compile errors fall through to `CAATINGA_BUILD_FAILED` with the compiler output in the hint. One function changed; both callers share it. No error code was added or renamed.

**Alternative not taken.** Asking `rustup target list --installed` before reclassifying would remove the guess entirely, but it adds a subprocess on the failure path and a dependency on `rustup` being present. It is noted in the PR as a possible follow-up.

**Limitation.** Still a heuristic over free-form output. A single line that names the target and also contains `not found` for another reason would be misclassified.

**Tests.** A regression test built from the real `stellar contract build` output for the typo, plus a positive test with a multi-line rustc missing-target note.

### PR #417: failed commands that can be pasted

**Problem.** `runCommand` built `Command failed: ...` with `args.join(" ")`. The docs tell users to re-run that command, but the testnet passphrase `Test SDF Network ; September 2015` split into several arguments and the `;` ended the command. Pasting gave `unexpected argument 'SDF' found` and `command not found: September`.

**Decision.** Quote for display only. Shell-safe arguments are printed as they are, so most messages are byte-for-byte unchanged; anything else is wrapped in single quotes. The subprocess still receives the argument array through execa, and no shell string is ever executed, so this cannot change behavior or introduce injection. The helper is internal to `@caatinga/core` and not exported.

**Limitation.** Quoting follows POSIX shells. Windows `cmd.exe` does not treat single quotes as quoting; PowerShell does. We kept one format for every OS.

**Tests.** Unit tests for the quoting rules, tests for both messages (`Command failed`, `Command timed out`), and a test that the raw argument array still reaches the subprocess.

### PR #421: `ctg doctor` as a colored checklist

**Problem.** Every doctor row went through `logger.info`, so a pass, a pass with warnings and a failure all started with the same blue `ℹ`, and the marker that told them apart was plain text. The row that blocks readiness got lost in a list of about fifteen, and a check that passed with warnings was shown as `✓`.

**Decision.** A small `logger.check(status, message)` (green `✓`, yellow `!`, red `✗` with red text, no `ℹ`), used for diagnostics, coverage rows and the final `Status:` line. Everything stays on stdout and the text is unchanged, so scripts that grep for `✓ <label>`, `✗ <label>` or `Status: ready` keep working.

**Limitation.** Under `NO_COLOR` or a non-TTY the colors go away like the rest of the CLI; the `!` for checks with warnings still distinguishes them. A script that matched the literal `ℹ ✓` prefix would need updating.

**Tests.** `logger.check` (stdout, markers) and `printDiagnostic` (pass, pass with warnings, fail); existing doctor command tests pass unchanged.

### Compatibility

All three changes are patch-level under `docs/internal/release/error-code-policy.md`: error codes, package exports and the `Code:` line are untouched, and only message text or classification of an existing code changes.

## What we did not fix

Friction log items 3, 5, 6 and 7 (doctor has no RPC reachability check, the wording of the Stellar CLI version warning, multi-line hint indentation, the bare `--source` parser error) are written up with a concrete suggestion each.
