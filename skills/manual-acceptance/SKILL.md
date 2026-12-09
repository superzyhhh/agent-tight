---
name: manual-acceptance
description: "After a batch of tickets is implemented, produce the manual acceptance handbook — only the checks a person must perform by hand, with steps and expected results, excluding everything the automated gate already proved. Invoke only when the user explicitly asks for a manual test handbook, a manual acceptance checklist, or a manual test plan; never run it automatically at the end of a ticket or a batch."
disable-model-invocation: true
---

# Manual Acceptance Handbook

After N tickets are done, the remaining question is narrow: **what must a person verify that no test can?** This skill produces exactly that handbook — steps, expected results, and a sign-off table — and nothing else.

The failure it prevents: an acceptance document that re-lists the automated suite, so the human either wastes an hour re-running tests or skims and signs off without looking.

**When this runs: only when the user asks.** This skill is never invoked by `/implement`, never at the end of a ticket, never at the end of a batch. If the user has not said "generate the manual test handbook" (or an equivalent), do not produce one — suggest it and stop.

## Inputs

Read, in this order, and stop when the picture is complete:

1. `.scratch/<feature>/README.md` — which slices are done, and each gate verdict.
2. `.scratch/<feature>/issues/NN-<slug>.md` — the acceptance criteria per ticket.
3. `.scratch/<feature>/spec.md` — only for end-to-end flows that span tickets.
4. `<slice>/gate/` — the automated evidence that already exists.

Do not read source code to guess behaviour. If a criterion cannot be understood from the artifacts, ask the user rather than inventing a step.

## Decide what is manual

Classify every acceptance criterion into one of three buckets:

| Bucket | Goes in the handbook? | Test |
| --- | --- | --- |
| **Automated** | No — cite the artifact instead | A test, gate run, or `tree_hash` check already proves it |
| **Human-observable** | Yes | A person can see, hear, feel, or judge it: layout, copy, colour, ordering, latency feel, permission prompts, messages under real data |
| **Not observable** | No — note why | Internal state with no external surface; say so explicitly instead of writing a fake step |

Cross-ticket flows are always human-observable when they cross a boundary no test covers: login → action → persisted result, a background job landing in a second screen, a failure that only appears with real credentials.

## Produce

Write `.scratch/<feature>/acceptance/handbook.md`. Screenshots, recordings, and captured payloads go in `.scratch/<feature>/acceptance/evidence/` and are referenced by relative path.

Structure:

```markdown
# Manual Acceptance — <feature> (<N> tickets)

**Slices covered:** 01-foundation … 13-acceptance (gate: green / unverified)
**Environment:** <URL, app path, or CLI entry point> · <browser / OS / device>
**Test data:** <accounts, fixtures, seeds; how to reset>
**Already automated (do not re-run):** <list of gate artifacts and the criteria they cover>

## MA-01 <one-line title>
- **Ticket:** 03-frontend-stream
- **Covers:** "<quoted acceptance criterion>"
- **Preconditions:** <state, data, login, feature flag>
- **Steps:**
  1. <action>
  2. <action>
- **Expected:** <observable result — what appears, where, with what text>
- **Result:** [ ] pass  [ ] fail  [ ] blocked — <notes>

## Regression smoke (5 minutes)
1. <the three to five paths a change in this batch could break>

## Sign-off
| Case | Ticket | Result | Notes |
| --- | --- | --- | --- |
| MA-01 | 03 | | |
```

## Rules

1. **Manual only.** Every case must be unprovable by the existing suite. If a case duplicates an automated check, delete it and cite the artifact.
2. **One criterion, one case.** Trace each case to a quoted line from its ticket. A case with no source is a case to cut.
3. **Steps are actions, expectations are observations.** "Open Settings → Integrations" is a step; "the page works" is not an expectation. Say what appears, where, and with what wording.
4. **No invented behaviour.** If the ticket does not specify the expected result, write `expected: unspecified — confirm with the author` rather than inventing a standard.
5. **Include the ugly cases a human can see:** empty state, very long text, permission denied, expired session, slow network, double click. Skip edge cases only a test can see.
6. **State setup and reset.** The reader must be able to reach the precondition from a clean environment, and leave it clean afterwards.
7. **Group by user journey, not by ticket.** One journey may cover three tickets; number cases `MA-NN` and keep the ticket link per case.
8. **Keep it short.** If the batch warrants twelve cases, write twelve. A handbook someone actually executes beats a complete one nobody opens.

## Adapt to the surface

- **Web** — URL, viewport, account; screenshots for anything visual.
- **CLI** — exact command, working directory, expected stdout shape and exit code.
- **API** — `curl` equivalent, expected status and body fields.
- **Desktop / mobile** — app build, device, and where to tap; note anything only visible on a real device.

## Handing back

Report the handbook path, the case count, and which criteria were excluded as already automated. Keep the exclusion list in the handbook so the next reviewer can see the split without re-deriving it.
