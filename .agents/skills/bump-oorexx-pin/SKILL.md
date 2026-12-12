---
name: bump-oorexx-pin
description: Use when updating correxxt's pinned ooRexx interpreter, ooTest suite, and oodocs reference or verifying a PR that changes those pins.
---

# Bump the ooRexx pin

1. Check open PRs and active worktrees for an existing bump. Continue on its owning branch, or start one branch from current main. Record the starting pins. For the target snapshot, verify the runtime mirror commit and its SVN revision, then verify the ooTest and oodocs revisions independently against their upstream histories. Explain why the three belong together; their revision numbers need not be adjacent.

2. Update the tracked pins. Use the repository's setup script and preflight to materialize and verify the checkouts and oracle. Apply the clean-room boundary, pinned-source write restrictions, and 8 GiB execution cap in the [repository instructions](../../../AGENTS.md). Run one Cargo command at a time. Follow the [developer guide](../../../docs/developing.md) to regenerate the interface and inventory tables, extract the documentation fixtures, and check the public headers against the new pin. Inspect the generated diffs for upstream changes that need corresponding implementation or test coverage.

3. When ooTest changes, regenerate both concurrency fixtures from its pinned checkout. The test prints the derived list and exclusions when `REXX_CONCURRENCY_ROOT` is set to the suite's `ooRexx` directory and returns before either assertion. Update both fixtures as applicable, then validate them from the repository root with the variable **unset**:

   ```sh
   env -u REXX_CONCURRENCY_ROOT cargo test -p correxxt --test concurrency_tests the_derived_list_is_the_committed_one -- --exact
   ```

4. For each changed result, run the smallest distinguishing program through both interpreter entry points under equivalent conditions. Capture stdout, stderr, exit status, and the relevant condition code or SIGL separately. Check the failing path through the suite harness too. Preserve [existing rulings](../../../docs/design/decisions.md). Move newly matching witnesses into ordinary oracle-checked coverage. Record the exact remaining differences; avoid broad fixture allowances. Bring genuinely unruled language behavior to the owner with the program and both results.

5. Run the affected checks from the [testing guide](../../../docs/design/testing.md), then verify the [Gate workflow](../../../.github/workflows/gate.yml) on the intended PR head. Reuse an existing run for that SHA. Confirm that **workspace in gate mode** actually executed with `REXX_CORPUS_GATE=1` and passed; a successful decision job can leave the workspace job skipped. Report all three pins, the tested commit, the run link, actual pass/fail/ignored counts, and any unresolved differences.
