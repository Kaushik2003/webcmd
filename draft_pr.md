# Fix #314: `browser run` reuses a dead page/context

Fixes https://github.com/agentrhq/webcmd/issues/314

## The problem, in plain terms

When you run `webcmd browser run` against an existing Session, WebCMD tries to
reuse the browser tab (page) it already has open for that session instead of
opening a new one every time — that's normal and good for performance.

But there's one check it relies on to decide "is this tab still good to use?":
`page.isClosed()`. The bug is that this check can lie. If the browser's
connection dies in a weird way (crashed tab, killed process, connection
dropped from outside Playwright's normal close path), `page.isClosed()` keeps
saying "nope, still fine!" even though the tab is actually dead. Every real
command sent to it then fails with:

```
QuickJS promise rejected: Target page, context or browser has been closed
```

And because nothing ever told WebCMD "hey, this tab is actually dead, stop
using it," the *next* `browser run` command picks the same broken tab again.
And the one after that. It just keeps handing out the same dead lease forever
— which is exactly what the reporter saw.

There was also a second, sneakier spot with the same root cause: after a
script finishes running, WebCMD takes a snapshot of the page to build a
before/after diff. If *that* snapshot step hits the same "connection is dead"
error, WebCMD was just shrugging it off as a warning and reporting the run as
successful — without ever flagging that the tab needs to be thrown away. So
even a run that *did* detect the dead connection wasn't fixing anything for
next time.

## What we changed

We didn't invent anything new here — the codebase already has a working
pattern for this exact kind of problem in a couple of other places
(`newPageAttempt`, `navigatePageAttempt`), where it does a real network round
trip to double check a connection is alive, and if that round trip fails, it
throws away the broken session and starts a fresh one. We just applied that
same pattern to the two spots that didn't have it yet:

1. **When reusing a tab** (`getPage()` in `session-manager.ts`): right before
   handing back a "looks fine" tab, we now double-check it with a real
   round-trip call to the browser (this call was already being made anyway,
   we just now pay attention to whether it fails). If that check fails with
   the "connection closed" error, we throw away the broken session, close the
   dead tab, and transparently get a fresh tab instead — the caller never
   sees the difference, they just get a working page.

2. **When the after-run snapshot fails** (`runner.ts`): if that snapshot step
   hits the same "connection closed" error, we still report the run as
   successful (the user's script may well have actually worked!), but we now
   also flag the session as needing a reset, so the *next* command on that
   session gets a clean tab instead of the dead one.

Net effect: a dead tab now gets detected and replaced automatically, instead
of being handed out over and over.

## Files touched

- `src/browser/runtime/local-cloak/session-manager.ts` — the actual fix for
  point 1 above (reused-tab liveness check + fallback to a fresh tab).
  Also added a small helper method other code can call to say "this
  session's connection looks dead, throw it away."
- `src/browser/run/runner.ts` — the fix for point 2 (flagging a dead
  connection after a successful run, instead of silently swallowing it).
- `src/browser/run/types.ts` — small plumbing: pulled the "is this a
  connection-closed error" check into one shared place instead of having it
  live only inside `session-manager.ts`, and added the option that lets
  `runner.ts` signal "this session's connection looks dead" upward.
- `src/browser/runtime/local-cloak/actions.ts` — wires the signal from
  `runner.ts` back to the session manager's new helper, so a run that
  detects a dying connection actually triggers the cleanup.
- `src/browser/run/runner.test.ts` and
  `src/browser/runtime/local-cloak/session-manager.test.ts` — new tests
  (see below).

## Tests

- **New test in `session-manager.test.ts`**: simulates the exact bug —
  a tab where `isClosed()` says "still open" but the underlying connection
  check fails. Confirms WebCMD notices, throws away the broken session, and
  hands back a tab from a fresh session instead of the same broken one.
- **Two new tests in `runner.test.ts`**:
  - Confirms that when the after-run snapshot fails with a
    "connection closed" error, the run still succeeds but the
    "this connection is dying" signal fires.
  - Confirms that an *unrelated* snapshot failure (e.g. some other random
    error) does *not* trigger that signal — we only want to reset the
    session for the specific "connection is actually dead" case, not for
    every hiccup.
- Ran the **full existing test suite** (`npm test`) to make sure nothing
  else broke: all 442 test files / 5647 tests still pass.
- Ran `npm run typecheck` and `npm run build` — both clean.

## What this does *not* do (on purpose)

This is intentionally a small, focused fix. It does not:
- Retry the user's script automatically after a dead connection is detected
  mid-run — if a script has already clicked buttons or submitted forms, blindly
  replaying it could cause duplicate side effects. We only fix the *lease*,
  not the in-flight script.
- Touch the `navigatePage` path used by adapter commands (issue #293, already
  assigned to another contributor) — different code path, same family of
  error message, but a separate fix.
- Add any kind of proactive/background health-checking of idle browser
  connections — this fix only kicks in when a connection is actually used
  and found to be dead, which is enough to close out #314.
