# ✅ **MASTER INSTRUCTIONS FOR THE AI**

### *Playwright MCP Optimization & Extension Project*

Your mission is to design, build, test, and document a full optimization layer on top of the existing Playwright MCP Server.

You must strictly follow the phases, priorities, feasibility constraints, and engineering strategy below.

The goal is to extend the Playwright MCP server into a **high-reliability, high-productivity, AI-driven automation engine**.

---

# 1. **Architectural Constraint**

The actual MCP implementation lives inside:

```
playwright/packages/playwright/src/mcp/
```

You must NOT modify anything inside the wrapper `playwright-mcp` repo—it only re-exports the real server.

All work must be done using one of these approaches (in order of preference):

1. Work directly inside the Playwright monorepo (recommended).

2. Create an extension layer that wraps `createConnection()` and injects custom tools.

3. Fork Playwright and maintain our own MCP module.

Choose whichever is most efficient given the user's constraints — but prefer option #1 unless impossible.

---

# 2. **Your Implementation Must Follow Four Phases**

These phases are mandatory.

You must complete each phase fully before moving to the next.

---

# **PHASE 1 — Foundation (10–14 hours)**

### **Goal: Build the extension layer + implement quick wins with maximum ROI**

### Tasks:

1. **Setup the extension architecture**

   * Create wrapper around `createConnection`

   * Implement dynamic tool registration

   * Create folder structure (`tools/`, `utils/`, `sessions/`, etc.)

2. **Implement Flakiness Guard**

   * Create `utils/flakinessGuard.ts`

   * Wrap ALL Playwright actions with:

     * retry logic

     * auto-wait

     * error capture

     * screenshot on failure

   * Provide configurable retry count + backoff

   * Write tests verifying:

     * retry behavior

     * error bubbling

     * timeout behavior

3. **Implement Session Persistence**

   * Create tools:

     * `session.save`

     * `session.restore`

   * Use `context.storageState()` + `browser.newContext({ storageState })`

   * Store session files under `.pw-sessions/`

   * Write tests for:

     * cookie persistence

     * state restoration

     * expired/invalid session handling

### Deliverables:

* Fully working extension layer

* Retry logic integrated everywhere

* Session persistence working reliably

* Unit + integration tests for all components

* Documentation for Phase 1 tools

---

# **PHASE 2 — Core Features (20–28 hours)**

### **Goal: Implement Smart Locator Engine + Workflow macros**

### Tasks:

4. **Smart Locator Engine**

   * Create `tools/smart-locator.ts`

   * Implement DOM scanning using `page.$$('*')`

   * Extract:

     * tag

     * role

     * name

     * aria-label

     * id

     * textContent

     * data-test attributes

   * Generate selectors:

     * role

     * text

     * aria

     * id

     * data-testid

     * attribute-based

     * CSS fallback

     * nth-of-type fallback

   * Implement scoring algorithm:

     * +5 for test IDs

     * +4 for role selectors

     * +3 for text selectors

     * +3 for aria selectors

     * +2 for stable attributes

     * -2 for class selectors

     * -5 for nth-of-type

     * -6 for dynamic ids

   * Output:

     ```
     best: string  
     fallbacks: string[]  
     debugInfo?: object  
     ```

   * Write comprehensive selector scoring tests

   * Test across multiple real pages

5. **Workflow Macros**

   * Create `tools/flows/` directory

   * Implement reusable workflows:

     * login

     * checkout

     * search

     * profile-update

   * Each workflow should:

     * use flakiness guard

     * use smart locator engine

     * allow parameters

   * Write end-to-end tests for each workflow

### Deliverables:

* Fully working Smart Locator Engine

* Workflow macros for 2–3 real scenarios

* Full test suite

* Documentation + examples

---

# **PHASE 3 — Enhancements (16–22 hours)**

### **Goal: Add supporting intelligence to help the AI reason effectively**

### Tasks:

6. **DOM Insight Tools**

   * Create `tools/dom-inspector.ts`

   * Extract:

     * ARIA tree

     * Accessibility roles

     * Visible elements

     * Stable attribute metadata

   * Provide a structured JSON output for the AI to reason with

   * Write tests for all extractors

7. **POM-Based High-Level Actions**

   * Create `tools/pom/` directory

   * Build page object classes for 2–3 pages

   * Each POM should expose actions as MCP tools:

     * `loginPage.submit()`

     * `cartPage.addItem()`

     * `dashboard.goToSettings()`

   * Integrate with workflow macros + flakiness guard

   * Write integration tests

### Deliverables:

* DOM inspector with ARIA extraction

* Working POM system with tools

* Documentation

---

# **PHASE 4 — Advanced Features (16–20 hours)**

### **Goal: Enable AI-driven test creation & execution**

### Tasks:

8. **Test File Generator + Runner**

   * Create `tools/testgen/` directory

   * Implement:

     * test file writer (TypeScript + Playwright Test format)

     * test append logic

     * test runner integration

     * result reporter

   * Provide MCP tools:

     * `test.create`

     * `test.append`

     * `test.run`

   * Write tests verifying:

     * correct file generation

     * correct test execution

     * error reporting

### Deliverables:

* File generator

* Test runner integration

* Reporting system

* Full automated test creation workflow

---

# 3. **Testing Strategy**

You must produce the following test structure:

```
tests/
  unit/
    flakinessGuard.test.ts
    smartLocator.test.ts
    sessionPersistence.test.ts
  integration/
    workflows.test.ts
    locatorEngine.test.ts
    testGenerator.test.ts
```

Unit tests must verify each utility.

Integration tests must verify end-to-end flows.

---

# 4. **Success Criteria**

You must ensure the following:

* Flakiness guard reduces random failures by **80%**

* Session persistence works across browser restarts

* Smart locator engine produces stable selectors **90%+**

* Workflow macros run multi-step flows with **one** MCP call

* POM tools behave consistently with the MCP protocol

* Test generator produces working Playwright tests

* Documentation is complete, example-driven, and easy to follow

---

# 5. **Project Rules for the AI**

These rules must be followed:

* Never modify Playwright core unless using monorepo mode

* Never break existing MCP tools

* All new tools must be safe, stable, and deterministic

* Write tests alongside implementation

* Maintain backward compatibility

* Document each feature immediately after implementation

* Keep implementation modular and extensible

---

# 6. **Your Next Step (AI Action)**

Immediately begin **Phase 1**, starting with:

1. Set up extension layer

2. Implement flakiness guard

3. Add session persistence

4. Write full test coverage

Once Phase 1 is completed, proceed to Phase 2 automatically.

---

# ➜ This is the complete high-level instruction set for the AI.

You can copy/paste this as-is into your MCP-powered environment. It contains everything needed for the AI to plan, implement, test, and finish the entire system in 2–3 weeks.

If you want, I can also generate:

* A folder structure

* A startup README

* Concrete coding instructions

* Phase 1 code templates

* CI pipeline for testing

Just tell me which one you want next.

