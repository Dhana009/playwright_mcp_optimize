# Phase 5 — AI-Assisted Debugging & Self-Healing Tests

**What is it?**
Phase 5 is the “autopilot” layer: an AI-driven system that observes failing tests, diagnoses root causes, proposes and optionally applies fixes (selectors, waits, assertions), validates fixes by re-running tests, and creates safe, auditable changes (patches or PRs) — all while keeping a human in the loop. It’s designed to drastically reduce manual triage time and keep test suites healthy automatically.

---

## Why this matters (theory + motivation)

* Most QA time is spent **triaging** failures, not designing tests. Failures often repeat for the same reasons: locator drift, timing issues, test data changes, or environment flakiness.
* Automating diagnosis and targeted fixes (self-healing) returns value by reducing mean time to repair (MTTR), improving CI stability, and letting engineers focus on features instead of brittle tests.
* This layer must be **conservative and auditable**: automatic fixes should be reversible and human-reviewable to avoid introducing incorrect behavior into the suite.

From an interview perspective: Phase 5 demonstrates end-to-end production thinking — observability, automated remediation, safety, and human-in-the-loop governance.

---

## High-level Objectives

1. **Failure Capture & Enrichment** — collect traces, screenshots, logs, DOM snapshots, and metadata for every failing test.
2. **Root Cause Analysis (RCA)** — classify failure type (selector drift, timing, environment, data, regression, flake).
3. **Auto-Fix Engine** — for classes of fixable causes, propose code changes (selector swap, add wait, increase timeout, change assertion), run candidate fixes in an isolated branch/workspace.
4. **Validation & Confidence Scoring** — re-run tests, produce pass rate and confidence score for each fix.
5. **Safe Application** — create draft patches or auto-PRs with explanation, test results, and a rollback plan; optionally auto-apply low-risk fixes under strict policy.
6. **Metrics & Feedback Loop** — record healing success, false positive rate, human approvals, and use this data to improve heuristics.
7. **Human-in-the-Loop Controls** — approvals, audits, and feature flags to control automation levels.

---

## Core Components & Architecture

```
MCP Extension Layer (existing)
├─ Phase1..4 modules
└─ Phase5: self-heal/
   ├─ collector/            # failure capture + enrichment
   ├─ rca/                  # classifiers + heuristics
   ├─ fixer/                # candidate generators (selectors, waits)
   ├─ sandbox/              # isolated runner for validation
   ├─ pr-manager/           # create draft patches/PRs
   ├─ policy/               # governance, thresholds
   ├─ metrics/              # logs, dashboard data
   └─ ui-notifications/     # Slack/email/MCP client hooks
```

### Important design principles

* **Immutable evidence:** every failure stores trace + DOM snapshot + logs for audit.
* **Idempotent fixes:** fixes are small, reversible, and accompanied by tests.
* **Human review as default:** create PRs by default; auto-apply only for low-risk categories and with explicit opt-in.
* **Explainability:** each proposed change must include why it is proposed (RCA) and the confidence score.
* **Safety-first:** do not rewrite assertions or remove tests automatically without human approval.

---

## Failure Types the System Handles (examples)

* **Locator Drift** — selector no longer matches; new selector available via Smart Locator.
* **Timing/Async Issues** — element present but not interactive; missing waits, animation delays.
* **Visual/Regressive UI Change** — DOM structure changed; requires POM update.
* **Data/Fixture Breaks** — test data missing or mutated.
* **Infrastructure Flakes** — network timeouts, environment issues (mark flaky, schedule re-run).
* **Test Bug** — real assertion failure (human required).

---

## Detailed Implementation Plan (step-by-step)

### Phase 5.0 — Prep (2–4 hours)

* Add a `self-heal/` module skeleton in `tools/`.
* Define the events and data schema for failure capture (trace, screenshots, DOM snapshot, stdout/stderr, test metadata).
* Ensure Playwright runner produces JSON results and traces (Phase 4 already provides).

### Phase 5.1 — Failure Capture & Enrichment (6–10 hours)

**Deliverable:** `collector` tool that runs after `test.run` or hooks into CI to collect enriched failure artifacts.

Steps:

1. On failure, store:

   * test name, file, line (if available)
   * trace zip, screenshots, video (if enabled)
   * DOM snapshot via `dom.inspectPage` at failure time
   * console logs and network logs (if captured)
2. Normalize artifact paths and save metadata to a store (filesystem or simple DB like SQLite / JSON store).
3. Tag with environment, branch, commit hash.

**Tests:** verify artifacts saved, integrity checksums, sample retrieval.

### Phase 5.2 — Root Cause Analysis (RCA) Engine (8–12 hours)

**Deliverable:** `rca` classifier that labels failure type and returns hints.

Steps:

1. Implement heuristic classifier rules first (fast, deterministic):

   * If locator lookup returns 0 matches but similar elements found → Locator Drift.
   * If element found but not actionable (not clickable) and `isVisible=false` → Timing / overlay issue.
   * If network error pattern in logs → Infra.
   * If assertion message contains expected/received mismatch and DOM shows different content → Regression vs Data.
2. Add lightweight ML model later if needed (optional): train classifier on historic labeled failures.
3. Output:

   ```json
   { type: "LocatorDrift", score: 0.87, evidence: {...}, suggestedActions: [...] }
   ```

**Tests:** simulate failure artifacts and assert correct RCA labeling.

### Phase 5.3 — Auto-Fix Candidate Generator (8–14 hours)

**Deliverable:** `fixer` module that proposes changes.

Fix strategies per failure type:

* **LocatorDrift**

  * Use Smart Locator Engine to propose new selector(s).
  * Generate code patch: replace selector constant in POM or test file.
  * Optionally add fallback locator in POM's selector map.
* **Timing**

  * Propose inserting `await page.waitForSelector(selector, { state: 'visible', timeout: X })` before action OR convert `page.click()` to `locator.click({ trial: true })`-style safe action with built-in waits.
* **Flaky infra**

  * Suggest marking test as flaky or increase global timeouts; better: schedule rerun and add retry metadata rather than changing tests first.
* **Data / Fixtures**

  * Suggest test data fix or create missing fixtures (human required).
* **Regression**

  * No auto-fix — produce detailed RCA and file issue.

Candidate packaging:

* Each candidate patch includes:

  * patch diff (unified)
  * reason text (RCA)
  * confidence score (0–1)
  * test-run metadata (sanity runs run in sandbox)

**Tests:** generate candidate patches from sample failures.

### Phase 5.4 — Sandbox Validation Runner (6–10 hours)

**Deliverable:** `sandbox` runner that applies patch in isolated workspace and re-runs affected tests.

Steps:

1. Create branch or temporary workspace (copy repo or use git worktree).
2. Apply patch (git apply).
3. Run `npx playwright test <affected tests>` with traces/screenshots enabled.
4. Collect results and compute confidence:

   * pass rate, side-effects, duration delta.
5. If patch improves pass rate with no regressions → success candidate.

**Safety:** sandbox must never auto-push to main without explicit approval.

**Tests:** validate sandbox applies patch and runs tests reproducibly.

### Phase 5.5 — PR Manager & Human Workflow (4–8 hours)

**Deliverable:** `pr-manager` that creates a draft PR with:

* patch
* test run results
* RCA explanation
* "how to review" checklist

Steps:

1. Create branch `selfheal/<test>-<timestamp>`.
2. Commit patch and push to remote (or create local draft artifacts if no remote).
3. Create PR (use GitHub/GitLab API) or produce a local bundle if offline.
4. Notify stakeholders (Slack, email, or MCP client message) with summary and link.

**Policy:** By default require at least one approver. Optionally auto-merge if confidence > threshold and policy allows.

**Tests:** mock GitHub API to assert PR content.

### Phase 5.6 — Metrics, Audit & Feedback Loop (4–6 hours)

**Deliverable:** `metrics` and audit logs.

Track:

* number of failures processed
* candidate fixes created
* fixes merged vs rejected
* healing success rate
* false positive rate (human reverts)

Use this data to refine heuristics and tune confidence thresholds.

### Phase 5.7 — Human-in-the-Loop Dashboard / Notifications (4–8 hours)

**Deliverable:** concise notification format in MCP responses or Slack.

Include:

* failure snapshot (one image + one-click trace link)
* RCA summary sentence
* proposed patch + diff link
* run results (before / after)
* Approve / Reject actions (via link or MCP command)

---

## Policies & Safety Rules (must be enforced)

* **Never auto-change assertions** without human review.
* **Only selectors & waits** are eligible for auto-fix with auto-apply (if policy enabled).
* **Keep changes minimal** — prefer adding fallbacks or safer waits over replacing logic.
* **Require tests for any patch** — candidate must pass sandbox runs.
* **Audit trail for everything** — who approved, when, what changed.
* **Opt-in automation levels**: (a) notify-only, (b) create draft PR, (c) auto-apply low-risk fixes.

---

## Testing Strategy for Phase 5

* **Unit tests**: RCA heuristics, diff generator, confidence scoring.
* **Integration tests**: simulate fresh failures and run full self-heal pipeline up to PR creation (use stubbed git + remote).
* **End-to-end tests**: on a sample repo with intentional flakiness, exercise auto-fix flow and measure healing rate.
* **Safety tests**: ensure policy prevents disallowed auto-apply cases.

---

## Success Criteria & Metrics

* [ ] Average triage time per failure reduced by ≥50% (tracked)
* [ ] Healing success rate (auto-applied or merged PRs that actually fix issue) ≥70% for selector/timing fixes
* [ ] False positive (incorrect auto-fix requiring revert) <10%
* [ ] Human approval latency under 24 hours for draft PRs
* [ ] Detailed audit logs for each action

---

## Time Estimate (rough)

* Prep + Collector: 2–4 hours + 6–10 hours = **8–14h**
* RCA: **8–12h**
* Fix Generator: **8–14h**
* Sandbox Runner: **6–10h**
* PR Manager + Notifications: **4–8h**
* Metrics & Dashboard: **4–6h**
* Testing & Documentation: **8–12h**
  **Total:** ~46–76 hours (approx. 2–3 weeks for a single engineer to deliver a robust, production-ready system)

---

## Interview Prep — How to explain Phase 5 (short, confident)

“I built an AI-assisted self-healing layer for Playwright. It captures failing test artifacts, runs a deterministic RCA to classify failure causes, generates safe candidate fixes (mainly selector swaps and wait insertions), validates each fix in an isolated sandbox by re-running targeted tests, and opens a human-reviewable PR with evidence and confidence scores. This pipeline reduces triage time substantially while preserving safety via auditable changes and human-in-the-loop approvals.”

**Common interview questions & strong answers**

* *How do you avoid incorrect fixes?* — “We sandbox and re-run tests, require passing validation, keep changes minimal, and default to PRs requiring human approval; auto-apply is opt-in and gated by confidence thresholds.”
* *How do you detect locator drift vs real regression?* — “We compare recent DOM snapshots and run smart-locator; if content semantics changed (e.g., label text changes) we surface as regression and avoid auto-fix.”
* *Can the system learn?* — “Yes — keep labeled outcomes (accepted/rejected) to improve RCA heuristics over time or train a classifier for higher accuracy.”

---

## Practical Exercises

1. **Manual Simulation:** Inject locator changes in a small test repo and run the self-heal pipeline; inspect PRs produced.
2. **Create Failures Matrix:** Build data set of failure types and test that RCA labels them correctly.
3. **Policy Experiments:** Run with `notify-only` for one week, then enable `pr-create` for a second week and evaluate metrics.
4. **Human Review Drill:** Practice quickly evaluating a proposed patch using the provided evidence template (trace + DOM snapshot + diff + sandbox results).

---

## Final Notes & Next Steps

* **Prioritize**: start with LocatorDrift and Timing fixes (highest ROI and lowest risk).
* **Iterate**: collect metrics and refine heuristics — don’t start with ML; heuristics + feedback is faster and safer.
* **Govern**: define company policy for auto-apply thresholds.
* **Integrate**: plug into CI and team notifications for maximum impact.

Would you like me to generate:

* concrete TypeScript templates for `collector`, `rca`, and `fixer` modules?
* a draft PR template message and approval checklist?
* a sample end-to-end run using a toy repo (code + tests)?
