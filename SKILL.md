---
name: prd-audit
description: Use when the user says PRD audit, plan audit, spec audit, verify this PRD/plan/spec/ticket, or asks whether a written plan is build-ready or matches the codebase — the DEFAULT for auditing any build-shaped document (PRD, spec, plan, ticket, RFC) against the current state of the code, before anything is built from it.
---

# PRD Audit

Zero-assumption audit of a build-shaped document (PRD, spec, plan, ticket) against the codebase it targets. Core principle: **a PRD is a set of claims about code plus a set of instructions for changing it — every claim gets eyes-on verification at current HEAD, and every instruction must be executable by a blind agent without inventing anything.** The document is the defendant; the code is the witness.

## Invocation

`/prd-audit <path-to-doc> [repo]` — repo defaults to the one the document names or the current working repo. Output is a **report only**; PRD amendments are applied only on explicit go.

## Non-negotiables

1. **Eyes-on rule.** Every claim the document makes about code ("X currently does Y", "the handler at foo.php:120", "we already validate Z") is verified by reading the cited code at current HEAD — in THIS audit. Memory of the codebase, however recent, is not evidence.
2. **Current-HEAD rule.** Verify against fetched, current main (`git fetch` first) — not the state the PRD was written against. A PRD aging while main moves is a primary failure mode; diff the assumed base against HEAD.
3. **Phantom-touchpoint rule.** Every external name the document uses — secret, env var, config key, table, column, endpoint, path, queue, cron — is grepped to a working consumer in the repo. A name that appears only in the PRD is a finding, not a fact, until environment-confirmed.
4. **Claim ledger.** Pass 0 extracts every claim and requirement into a ledger; nothing leaves without a verdict. Finding count is never a stop condition.
5. **Banned phrases** — writing any of these means stop and go read: "the PRD is probably right about", "presumably still", "should still be the case", "I recall that file".
6. **Report only.** Never edit the PRD or the code during the audit; every proposed amendment is exact replacement text, applied only on explicit go.
7. **Bugs only.** A finding needs a concrete wrong outcome if the PRD is built as written: a broken build, a red test suite, a 500 or crash, a security hole, data loss, wrong numbers, or a contradiction that makes two builders diverge on something that matters. Design preferences (extra lenses, stricter policies), wording polish, file names, and things a competent builder would do anyway (copy the house pattern) are not findings and stay out of the report.
8. **One pass.** A PRD audit is ONE whole-surface pass, closed by the Pre-report checklist, then one verdict. Slice-by-slice passes (anchors, then behavior, then tests, then access) never converge because each looks at one consumer class. A second audit only if the user asks; never offer one. The build-time code audit is the next gate, not another PRD pass.

## The Passes

Keep the ledger in the scratchpad. Announce scope in one line before Pass 1.

### Pass 0 — Decompose
0.1 Read the document end to end. `git fetch origin`; note HEAD of the target repo and, if the PRD states or implies a base commit/date, note the drift window.
0.2 Extract into the **claim ledger**, one row each: (a) every factual claim about current code/system state, (b) every named code anchor (file, function, line), (c) every external touchpoint name, (d) every requirement/instruction, (e) every number (limits, prices, timeouts, counts), (f) every stated test/gate/rollback step.
0.3 One-line scope declaration: doc, repo, HEAD, ledger row count.

### Pass 1 — Ground truth (claims vs code)
1.1 For each code claim and anchor: open the cited file at current HEAD and read enough surrounding code to judge the claim in context — not just the quoted line. Verdict per row: **TRUE** (holds, cite `file:line`) / **STALE** (was true, code moved/changed — cite both) / **FALSE** (contradicted by code — cite) / **UNVERIFIABLE** (claim about something outside the repo — flag for environment confirmation, never assume).
1.2 Phantom-touchpoint sweep: grep every external name to a working consumer; copy the exact spelling from that consumer. PRD spelling ≠ consumer spelling is a finding even when "obviously the same thing".
1.3 Behavior claims ("currently the sweep retries for 24h") get a deep-audit-style mini-trace of the actual path, not a comment read — comments lie; trace the code.

### Pass 2 — State drift & collisions
2.1 `git log` main since the PRD's assumed base (or its written date): any commit touching the PRD's target files is examined — does it invalidate a claim, pre-implement a requirement, or change the plan's ground?
2.2 In-flight collisions: open branches/PRs touching the same files or subsystems; a requirement already implemented, or half-implemented differently, is a finding.
2.3 Side-effect blindness: for every behavior the PRD changes, grep all consumers of that behavior (callers, readers of the table, consumers of the endpoint/format, consumers of any event or record the new code writes). A consumer the PRD doesn't mention is a finding when the change breaks it.
2.4 **Existing invariants** — a PRD sentence is a claim, not a settled rule. Compare every requirement with the code's existing invariants (trust rules, ownership, uniqueness, access rules). A requirement that silently breaks one is a finding even when the PRD states it as decided.
2.5 **Integration surface** — for every integration point: the DDL the new rows must coexist with (unique keys, constraints, engine/index limits), how the house runner actually spawns the process (environment, PATH, HOME), and what a reused shared pattern actually matches (read it; a "deny list" may be a path regex, not a content filter). Every external CLI flag or setting the PRD names is checked against the tool's current docs; a purpose-built flag the PRD missed is a finding if its absence causes a wrong outcome.
2.6 **Decision records** — read the repo's ADRs / decision records (e.g. `.adr/INDEX.md` in the main checkout; worktrees may not carry them). A PRD step that deletes or restructures against a recorded decision is a finding.

### Pass 3 — Internal analysis (document vs itself)
3.1 **Contradiction sweep** — requirements pairwise-consistent; every number, name, and term used identically everywhere (a value stated twice must match; a renamed concept must rename everywhere); requirements vs rollback plan vs test plan consistent.
3.2 **Ambiguity sweep** — each requirement admits exactly one implementation where it matters. Test: could two competent agents build different things from this sentence, and would the difference produce a wrong outcome? If yes, finding. Vague verbs ("handle", "support", "properly", "as appropriate") are the usual tell; flag them only when the divergence matters.
3.3 **Completeness sweep** — for each requirement: error paths, edge cases, and concurrent-access behavior specified? Migration/backfill steps for schema or data shape changes? Deploy ordering and rollback that actually reverses the change? A silent absence is a finding when building without it produces a wrong outcome (lost data, a stuck state, an unrecoverable deploy). Missing monitoring or logging alone is not.
3.4 **Feasibility sweep** — each instruction is possible in the actual architecture read in Pass 1 (framework version, store capabilities, existing patterns). A plan step assuming a capability the code lacks is a finding.
3.5 **Verification-gate sweep** — each requirement has a stated gate that would actually FAIL if the requirement were botched (not "tests pass"); every UNVERIFIABLE touchpoint from Pass 1 appears in the gates as an explicit environment-confirmation step; irreversible steps flagged with a real reversal path.

### Pass 4 — Adversarial verify
4.1 Attempt to refute each candidate finding against the code/doc; drop refuted ones with a ledger note.
4.2 **Blind-build simulation** — read the amended-in-imagination PRD as an agent with zero conversation context: walk it start to finish; the first point where you must invent, guess, or ask is a finding (ambiguity or gap) at exactly that step.
4.3 Coverage audit: every ledger row has a verdict; gaps mean return to the owning pass.
4.4 **Pre-report checklist** — mandatory, every item done before writing the report, so one pass is enough:
   1. Every code anchor re-opened at HEAD.
   2. Every caller of every signature the PRD changes, repo-wide.
   3. Every test that reads any file the PRD edits AS TEXT (`grep -rln '<basename>' tests/`); edits to those files break static pins.
   4. Every test that globs or scans the directory where the PRD adds a file.
   5. Lazy / conditional requires for every function the new code calls: is it loaded on that path?
   6. Direct-access and routing exposure for every new file the web server could serve (partials, includes, scripts reachable by URL).
   7. Every fixture or house idiom the PRD cites by `file:line` actually exists there.
   8. ADR / decision-record check (2.6).
   9. Every external tool flag/setting checked against current docs (2.5).
   10. Blind-build walk (4.2) of one full run needs no invention.
4.5 **Subagent findings** are not verified until you check each yourself against the code and honestly try to refute it. Label each: holds / downgraded / not proven / refuted.

### Pass 5 — Report
5.1 Citation recheck (every `file:line` reopened, exact) and blind readback (report self-contained, amendments locate themselves).
5.2 Emit exactly the schema below.
5.3 **Verdict first, everywhere.** The report's first line is the verdict, and the reply to the user starts with the same verdict word before anything else. See Verdict rules.

## Verdict rules

Exactly one of three words, decided mechanically from what survived Pass 4:

| Verdict | When | Meaning to the user |
|---|---|---|
| **FIX** | At least one finding, any severity P0-P3, whose amendment must land in the PRD (including "needs decision") | Do not build yet; amend the PRD. Say how many and the worst severity: `FIX: 2 P2, 1 P3`. |
| **READY WITH NOTES** | Zero findings; only environment-confirmation gates or watch notes | Build from the PRD as written; run the gates. |
| **READY** | Zero findings and nothing worth a note | Build. |

- A finding always carries an amendment. Anything that needs no change to the PRD is a note or a gate, never a finding.
- Never write "READY WITH AMENDMENTS", "BUILD-READY", "NOT READY" or any other hybrid. Severity lives in the count after FIX.
- Once the candidates that survive Pass 4 are only design preferences or polish (rule 7), the verdict is READY. Say so and stop auditing.

## Report Schema

```markdown
**Verdict: FIX | READY WITH NOTES | READY** — <FIX: count and worst severity, e.g. "2 P2, 1 P3"; otherwise one sentence why>

# PRD Audit — <doc> vs <repo>@<HEAD short-sha>

**Scope:** <claims extracted / requirements / anchors / touchpoints> · Drift window: <base→HEAD, N commits touching target files>

## Claim Table
| # | Claim (abridged) | Verdict | Evidence |
|---|---|---|---|
| C1 | "sweep retries failures for 24h" | FALSE | delivery.js:93 — 24*60*1000 = 24 min |
| C2 | ... | TRUE / STALE / FALSE / UNVERIFIABLE | file:line |

## Findings

### PA-1 · P0 · <Class> 
- **Where:** <PRD section/line> ↔ <code file:line when applicable>
- **Problem:** <one-sentence defect statement>
- **Evidence:** <what the code/doc actually says, cited>
- **Amendment:** exact replacement text for the PRD — paste-ready, admitting one implementation; or "needs decision — <the question only the owner can answer>"

## Environment-Confirmation Gates
- <every UNVERIFIABLE touchpoint + the exact on-box check that confirms it>

## Coverage
Claims verified N/N · anchors opened N/N · touchpoints grepped N/N · consumers swept for each changed behavior · <anything skipped, named, with reason>
Refuted candidates: <count>
```

Severity: **P0** falsehood or collision — building from it produces the wrong system · **P1** gap or contradiction that blocks a correct build (500s, red suites, data loss) · **P2** ambiguity where a blind agent would have to invent and could invent wrong · **P3** minor wrong outcome on an unlikely path. Every level is a real defect (rule 7); polish has no severity because it is not reported.

Classes: `false-claim` · `stale-claim` · `phantom-touchpoint` · `main-moved` · `already-built` · `inflight-collision` · `consumer-blind` · `contradiction` · `ambiguity` · `gap` (error/edge/migration/rollback/monitoring) · `infeasible` · `weak-gate` · `irreversible-unflagged`.

## Rationalizations — each means STOP and verify

| Excuse | Reality |
|---|---|
| "I wrote this PRD / reviewed this code recently" | Memory is not eyes. Main moved. Re-read at HEAD. |
| "The anchor is probably one line off" | STALE is a verdict, not a rounding error — the drift may hide a changed contract. Read it. |
| "That secret/table name looks standard" | Phantom touchpoints are the top PRD killer. Grep the working consumer. |
| "The author obviously meant X" | If it needs interpreting, two builders diverge. Ambiguity finding + exact amendment. |
| "Rollback section exists, so rollback is covered" | Read it against the change — does it actually reverse the migration/data write? |
| "Tests pass' is listed as the gate" | A gate must fail when the requirement is botched. Name the failing case. |
| "The claim table is huge, sample it" | Every claim, every row, every verdict. Sampling is assuming. |
| "I'll check tests / access / requires in the next pass" | There is no next pass. The Pre-report checklist runs now. |
| "The PRD says this rule is decided" | A PRD line is a claim. Check it against the code's existing invariants. |
| "This would be cleaner with X" | Preference, not a finding. Only wrong outcomes are reported. |
