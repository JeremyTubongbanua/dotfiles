---
name: auto-code-review
description: Review the current branch and its uncommitted changes with /code-review in a fresh Claude session in its own herdr tab, fix every P0, P1, and P2 finding in this session, and repeat for at most 3 rounds until a review finds none. Use when the user runs /auto-code-review or asks to review and fix their change automatically in a loop.
argument-hint: "[focus]"
---

# Auto Code Review

This session is the fixer. Each round, a fresh Claude session in its own herdr tab runs `/code-review` on this repository's working tree, so the review is not anchored on this session's reasoning. This session then fixes what it found, and the next round reviews the result. The bundled `auto-code-review` script next to this file (`~/.agents/skills/auto-code-review/auto-code-review`) opens each review tab and waits on it.

- A round is one review followed by one pass of fixes. There are at most 3 rounds, and the script refuses a 4th.
- P0, P1, and P2 findings get fixed. P3 findings are left alone and listed at the end.
- Each review covers the branch against trunk plus every staged, unstaged, and untracked change, because the fixes stay uncommitted.
- Review tabs are named `code review <n>` and open in this session's herdr workspace without taking focus. They are ephemeral sessions with a blank-slate context, so the loop closes every one of them when it ends, however it ends.
- State lives in `~/.local/state/auto-code-review/<repo>-<timestamp>/`, with a `round-<n>/` folder per round holding the prompt, the review, any declined findings, and the tab and pane.

## Start

1. Check that `HERDR_ENV` is `1`. If not, say this has to run inside a herdr pane and stop.
2. Check that there is something to review: commits on this branch since trunk, or uncommitted changes. If there is nothing, say so and stop.
3. Open round 1, passing `$ARGUMENTS` as the focus when it is not empty:

   ```sh
   ~/.agents/skills/auto-code-review/auto-code-review open [--focus "<focus>"]
   ```

   It prints the run folder, the round, the tab, where the review will land, and the wait command.

4. Start the waiter as a background command of this session that notifies you when it exits. Do not poll it.

   ```sh
   ~/.agents/skills/auto-code-review/auto-code-review wait <run>/round-<n>
   ```

5. Tell the user which tab the round is reviewing in, then stop until the waiter exits.

## When the Waiter Exits

| Exit | Output | Do |
|---|---|---|
| 0 | `READY <file>`, the findings, and how many are P0 to P2 | Read the review in full, then follow Fix. |
| 4 | `ATTENTION: <reason>` | Tell the user which tab needs them and why, then start the waiter again in the background. It does not report the same reason twice in a row. |
| 3 | `FAILED: <reason>` | Close the run's review tabs as in Report, report the failure, and stop the loop. Offer to start over with `/auto-code-review`. |

## Fix

When the waiter reports 0 findings to fix, the loop is done: go to Report.

Otherwise, take each P0, P1, and P2 finding, most severe first:

1. Check it against the code before changing anything. Reviews can be wrong.
2. If it is real, fix the root cause, and add or update a test when the tests missed the behavior.
3. Decline it only when the code shows it is wrong, or when fixing it needs a decision only the user can make, such as changing a public API or product behavior. Do not stop to ask the user mid-loop.

Write every declined finding to `<run>/round-<n>/declined.md`, one bullet each with its priority, title, and reason, so the next reviewer can weigh it.

Then run the relevant read-only verifications, such as tests, analyzers, type checks, and check-only format checks, and fix anything the fixes broke. Do not commit or push unless the user asked for that when starting the loop.

## Next Round

- If every finding this round was declined, stop and go to Report: another review of unchanged code would find the same things.
- If this was round 3, stop and go to Report. Say that round 3's fixes were not reviewed.
- Otherwise give the user one line on what this round found and fixed, then open the next round and wait on it as in Start:

  ```sh
  ~/.agents/skills/auto-code-review/auto-code-review open --run <run>
  ```

  The next reviewer gets the earlier reviews and declined findings, and reviews the whole change again.

## Report

First close every review tab of the run. The reviews stay in the run folder, so nothing is lost:

```sh
~/.agents/skills/auto-code-review/auto-code-review close <run>
```

It prints `closed`, `gone` (the user already closed it), or `could not close` with the reason for each round's tab. It only closes a tab still labelled `code review <n>`, so it never closes a tab that reused the id. If one could not be closed, say which.

For each round, give its tab, then one line per finding with its priority, its title, and what happened to it: fixed, with `path:line`, or declined, with the reason. Then give:

- why the loop stopped: a clean review, every finding declined, or 3 rounds used
- the P3 findings left alone
- the declined findings that need the user's decision
- the verification results
- that the fixes are uncommitted, unless the user asked for a commit
