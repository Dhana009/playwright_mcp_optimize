# PHASE 3 — Enhancements (Full plan)

## What is Phase 3?

Phase 3 delivers **supporting intelligence** that helps the AI reason about UIs and produces maintainable, high-level automation code. It contains two major deliverables:

1. **DOM Insight Tools** — structured introspection of pages (ARIA tree, accessibility metadata, visibility, stable attributes) so the AI can *understand* the page rather than blindly act on selectors.
2. **POM-based High-Level Actions** — a Page Object Model layer exposed as MCP tools so business actions become first-class tools (cleaner, reusable, testable).

This phase transforms raw automation into a stable, explainable, and maintainable system.

---

## Why Phase 3 matters (Theory & motivation)

* **DOM Insight Tools** let the model choose robust strategies (role vs text vs test id), detect accessibility issues, and explain *why* a selector is chosen. This reduces guesswork and debugging time.
* **POM layer** encapsulates UI knowledge (selectors, waits, assertions) and exposes business actions to the AI, dramatically improving readability, reuse, and reliability: single change to a POM fixes all flows that use it.

From an interview perspective, implementing Phase 3 shows you understand automation at the architecture level: observability + abstraction.

---

## Full Architecture (Deep explanation)

Phase 3 modules sit on top of Phase 1 & 2 (Flakiness Guard, Session Persistence, Smart Locator, Workflows).

```
MCP Extension Layer
├─ utils/
│  ├─ flakinessGuard.ts
│  └─ session.ts
├─ tools/
│  ├─ smart-locator.ts    (Phase 2)
│  ├─ dom-inspector.ts    <- Phase 3.1
│  └─ pom/
│     ├─ login.page.ts    <- Phase 3.2
│     ├─ cart.page.ts
│     └─ base.page.ts
└─ flows/                 (Phase 2)
```

**DOM Inspector**: executes inside page context using `page.evaluate()` to extract an accessibility/structural JSON: visible elements, bounding boxes, role/name, aria attributes, dataset keys, stable attributes (id, data-test), tag path, shadow-root info, and heuristics for "stability score."

**POM Layer**: A set of TypeScript classes representing pages; each class exposes small, deterministic methods (e.g., `loginPage.login(credentials)`) that internally use the Flakiness Guard and Smart Locator, and return structured MCP responses (success/failure, debugInfo).

Both tools are registered as MCP tools so any model client can query `dom.inspectPage` or call `pom.login.login`.

---

## Deliverables (what the AI must produce)

1. `tools/dom-inspector.ts` — MCP tool `dom.inspectPage` with options.
2. `tools/pom/base.page.ts` — BasePage class with utilities (safeClick, safeFill, waitFor, locate using smart-locator).
3. `tools/pom/*.page.ts` — Page objects for 2–3 primary pages (e.g., `login`, `dashboard`, `cart`).
4. Unit + integration tests (see Testing section).
5. Docs: README for Phase 3, examples of using `dom.inspectPage` and POM tools from MCP client.
6. Small demo scripts that use `dom.inspectPage` to generate a POM scaffold (optional but recommended).

---

## Phase 3 — Implementation Plan (step-by-step)

### Phase 3.1 — DOM Insight Tools (6–8 hours)

**Goal:** Provide the AI with a rich, structured view of the page.

### Tool name / API

* MCP tool: `dom.inspectPage`
* Input params:

  * `rootSelector?: string` — limit scope (optional)
  * `depth?: number` — depth of tree traversal (default 5)
  * `includeComputedStyles?: boolean` — optional
  * `includeShadowRoots?: boolean` — optional
* Output:

  ```ts
  {
    url: string;
    timestamp: string;
    elements: Array<{
      path: string;            // CSS path or accessible path
      tagName: string;
      role?: string;
      name?: string;           // accessible name / text
      text?: string;
      id?: string;
      classes?: string[];
      dataset?: Record<string,string>;
      aria?: Record<string,string>;
      stableAttributes: string[]; // e.g., data-testid, id
      boundingBox?: { x,y,width,height };
      visible: boolean;
      inShadowDOM: boolean;
      stabilityScore: number; // heuristic
    }>;
    summary: {
      totalElements: number;
      elementsWithTestIds: number;
      rolesDistribution: Record<string, number>;
      topStableSelectors: string[]; // quick picks
    }
  }
  ```

### Implementation Steps

1. **Create file** `tools/dom-inspector.ts`.
2. **Evaluate in page** using `page.evaluate((root, opts) => { ... }, rootSelector, opts)` to extract element data. Traversal algorithm: BFS up to depth limit, skip nodes that are non-visible (unless specified).
3. **Accessibility extraction**: Use `element.getAttribute('role')`, `element.getAttribute('aria-label')`, `element.getAttribute('aria-labelledby')`, and compute accessible name via `element.innerText` fallback.
4. **Bounding box** by `element.getBoundingClientRect()`.
5. **Stable attribute detection**: Prefer `data-testid`, `data-test`, `data-qa`, `id` if not computed/dynamic. Mark attributes matching regex like `/^\w+$/` as stable and mark dynamic-looking IDs (`id="ember123"`, `id="react-:r0:"`) as unstable.
6. **Stability scoring heuristic**: sum weights similar to smart-locator scoring. Add visible penalty for hidden nodes.
7. **Summary calculation**: aggregate counts and top stable selectors (generate top picks via `role=...`, `data-testid`, `#id`, `text=...`).
8. **Return structured JSON** and include `debugInfo` if asked.
9. **Wrap with flakiness guard**: ensure the inspector call is retried if page is loading or transient errors occur.
10. **Register the tool** in MCP registry.

### Tests

* Unit test: on static HTML fixture, validate output format and expected element counts.
* Integration test: run inspector on a sample React + a11y-enabled page and assert presence of roles and data-testids.

---

### Phase 3.2 — POM-based High-Level Actions (10–14 hours per 2–3 pages)

**Goal:** Provide maintainable, reusable page objects that expose crisp MCP tools.

### POM Structure

**BasePage (tools/pom/base.page.ts)** — utilities:

* constructor receives `page` and `context` handles (from MCP session)
* `safeClick(selectorOrHint, opts)` — uses Smart Locator if hint provided; wraps action in Flakiness Guard
* `safeFill(selectorOrHint, value, opts)`
* `safeSelect(selectorOrHint, value, opts)`
* `waitForStable(selectorOrHint, timeout?)`
* `getText(selectorOrHint)`
* `inspectElement(selectorOrHint)` — uses `dom.inspectPage` / smart-locator debug
* Helper to convert "hint" (text label, role, attribute) into a selector using `locator.smartFind`

**Specific POM classes** (e.g., `login.page.ts`, `cart.page.ts`):

* Expose methods like:

  * `login(username, password) => { success: boolean, debug?: any }`
  * `startCheckout(itemId, options) => { orderId?, debug }`
  * `addToCart(productId)`

Each POM method should:

1. Accept typed parameters and optional `modes` (e.g., `skipChecks: boolean`).
2. Resolve selectors via smart-locator (or use stored selectors in POM constant if available).
3. Use `safeFill`, `safeClick` etc. so every action inherits retries and error capture.
4. Return structured result with `status`, `timing`, `screenshots` reference, and `debugInfo`.

### API Exposure

Register MCP tools that map directly to POM actions, for example:

* `pom.login.doLogin` — params `{ username, password }`
* `pom.cart.addItem` — params `{ productId }`

### Implementation Steps

1. **Create `tools/pom/base.page.ts`**:

   * Implement helper wrappers and typing.
   * Inject Smart Locator service and Flakiness Guard.
2. **Create specific POM files** for target apps.

   * For each stable page, define a `SELECTORS` constant store that can be later updated.
   * Inside each POM method prefer to call `locator.smartFind` if the selector is missing or flagged stale.
3. **Tool registration**:

   * Each POM method maps to an MCP tool with clear schema and response typing.
4. **Documentation**:

   * For each POM file, add JSdoc describing methods, expected params, returns, and known limitations.
5. **Testing**:

   * Unit tests for BasePage (simulate page with Playwright test fixtures and spy on underlying Playwright API to ensure wrappers call with expected retries).
   * Integration tests: use flows that call `pom.login.doLogin` and assert landing page, session saved, and no thrown exceptions.

---

## Testing Strategy (Phase 3)

Maintain test structure under `tests/`:

```
tests/
  unit/
    domInspector.unit.test.ts
    basePage.unit.test.ts
    login.page.unit.test.ts
  integration/
    domInspector.integration.test.ts
    pomFlows.integration.test.ts
```

**Key test cases:**

**DOM Inspector**:

* Extracts ARIA roles and names correctly.
* Flags dynamic vs stable IDs.
* Produces bounding boxes and visibility flags.

**BasePage**:

* `safeClick` retries on a transient click failure and then succeeds (simulate via stub).
* `safeFill` respects flakiness guard timeout/backoff.

**POM**:

* `login` succeeds with valid creds (restore session after run).
* `login` fails deterministically for invalid creds and returns debugInfo with screenshot path.
* Workflows using POM + workflows in Phase 2 run end-to-end.

**Automation tests**: run the full stack in a headless CI job and ensure minimal flakiness.

---

## CI and Quality Gates

* Add Phase 3 tests to the main CI pipeline; run unit tests in parallel and integration tests in a dedicated job with Playwright browsers available.
* Enforce:

  * 100% test coverage for utility functions (flakiness scoring, attribute stability detection).
  * Linting and TypeScript strict mode (noImplicitAny, strictNullChecks).

---

## Documentation & Developer Experience

* Add `docs/phase-3.md` describing:

  * How `dom.inspectPage` works, its JSON schema, and examples.
  * How to add a new Page Object.
  * How to register a POM method as an MCP tool.
  * Best practices: prefer test IDs, keep POM methods idempotent, always return structured responses.
* Add example usage snippets for model clients:

  * Query `dom.inspectPage` to find elements and then call `pom.login.doLogin`.
* Provide an automated POM scaffold generator:

  * A small CLI that takes `dom.inspectPage` output and produces a starter POM file with suggested selectors.

---

## Interview Guidance — How to explain Phase 3

**Short but confident answer (2 min):**
Phase 3 builds observability and abstraction: a DOM Inspector gives the automation system semantic knowledge (roles, ARIA, stable attributes), and a POM layer encapsulates UI knowledge as typed, reusable actions exposed via MCP tools. This reduces flakiness and maintenance overhead, and allows AI-driven orchestration to work at the business-level, not low-level clicks.

**Possible interview questions & how to answer:**

* *How do you detect unstable selectors?* — explain regex heuristics for dynamic IDs, class instability scoring, and how inspector reports stabilityScore.
* *Why expose POM methods as MCP tools?* — explain encapsulation, single point of maintenance, and easier versioning/testing.
* *How do you debug POM failures?* — structured return (status + debugInfo), screenshots on failure, DOM snapshots from dom-inspector.

---

## Practical Exercises (to build mastery)

1. Run `dom.inspectPage` on a complex React page and produce a CSV of top 100 stable attributes.
2. Create a POM for the login page and implement `login()`; call it via MCP and verify session persistence.
3. Simulate a flaky component (e.g., delayed render) and test that `safeClick` retries and recovers.
4. Use the POM scaffold generator to create a starter POM and refine selectors using smart-locator + inspector feedback.

---

## Success Criteria (Phase 3 completion checklist)

* [ ] `dom.inspectPage` implemented and returns the described schema.
* [ ] Unit + integration tests for DOM inspector pass.
* [ ] `BasePage` implemented with flakiness-safe wrappers.
* [ ] 2–3 POM classes implemented and exposed as MCP tools.
* [ ] Integration tests demonstrate POM flows working end-to-end using smart-locator and session persistence.
* [ ] Documentation and sample usage are present.
* [ ] CI runs Phase 3 tests and enforces linting/TS strictness.

---

## Estimated Time & Risk

* DOM Insight Tools: **6–8 hours**
* POM Layer (2–3 pages): **10–14 hours**
* Tests & Docs: **4–6 hours**
  **Total:** ~20–28 hours (depending on app complexity)

**Risks & mitigations:**

* **Risk:** Shadow DOM / web components edge cases.
  **Mitigation:** optionally add `includeShadowRoots` param and use `shadowRoot` traversal where allowed.
* **Risk:** Large pages causing heavy evaluation costs.
  **Mitigation:** support `rootSelector` and depth limits; implement batching.
* **Risk:** App-specific selector semantics.
  **Mitigation:** keep POM selectors editable and use smart-locator fallback when POM selector becomes stale.

---

If you want, I will now:

* Generate exact TypeScript templates for `dom-inspector.ts` and `base.page.ts` (with full code and tests), **or**
* Produce the POM files (`login.page.ts`, `cart.page.ts`) with example MCP tool registrations and unit tests.

Pick one and I’ll produce the concrete code and test suites.
