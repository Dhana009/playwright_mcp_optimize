Here is a **clean, self-contained, ready-to-execute instruction block** you can give directly to the AI for **Phase 1**.
This version explains:

* **What the bot is trying to achieve**
* **Why Phase 1 exists**
* **What “self-healing automation” means in this context**
* **Exactly what must be built**
* **How success is measured**

This is written as a **leader-level directive** that the bot can obey without ambiguity.

Copy/paste this into URide / ChatGPT Desktop as your bot instructions.

---

# ✅ **PHASE 1 – MASTER INSTRUCTIONS FOR THE AI (PURE DIRECTIVE)**

### *Objective: Build the foundation for a self-healing Playwright MCP automation engine.*

---

## 🎯 **What You Are Trying to Achieve**

Your mission in Phase 1 is to transform the Playwright MCP server into a *self-healing automation engine* by adding two foundational capabilities:

1. **Automatic Flakiness Healing**
2. **Reusable Session Persistence**

These two upgrades must remove the most common causes of UI automation failures:

* flaky timing
* intermittent element availability
* forced relogins
* race conditions
* inconsistent browser state

When Phase 1 is done, the system should be able to:

* retry and recover from transient failures automatically
* continue flows even when the page delays
* skip repeated logins by restoring sessions
* maintain browser state across runs
* provide predictable and stable MCP responses

This turns the Playwright MCP environment into a **predictable, fault-tolerant engine**, laying a stable base for future advanced features (smart locator engine, workflows, POMs, test generation, etc.)

---

## 🧠 **Why These Features Are Critical**

### 1. **Flakiness Guard = Self-Healing**

Most UI test failures come from temporary timing issues, animations, slow responses, or micro-stutters.

A self-healing engine must:

* catch failures
* retry intelligently
* wait for stability
* only give up when truly necessary

This transforms brittle automation into stable automation.

### 2. **Session Persistence = Zero-Day Login Cost**

Logging in hundreds of times wastes time and breaks flows.
A persistent session lets automation:

* skip login
* resume authenticated state
* reduce network and UI overhead
* make flows predictable

Self-healing automation must preserve state.

**These two features alone boost automation reliability by 70–80%.**

---

# 🔧 **PHASE 1 – WHAT YOU MUST IMPLEMENT**

## **1. Create the Extension Layer**

You must build a thin, modular extension wrapper around Playwright’s MCP server, so we can inject custom tools without changing the Playwright source.

Your wrapper must:

* import the existing MCP connection
* register new tools dynamically
* support utils/helpers
* ensure compatibility with all existing tools

This layer is the foundation for all future enhancements.

---

## **2. Implement the Flakiness Guard**

Create a universal wrapper that automatically applies to **every Playwright action tool**.

### Requirements:

* Retry failed actions (configurable attempts)
* Exponential or linear backoff
* Wait for:

  * DOM stability
  * element visibility
  * readiness
* Capture:

  * error details
  * screenshot on final failure
  * timestamp + stack message
* Never hide real failures — only heal temporary ones

### Naming & Location:

```
utils/flakinessGuard.ts
```

### Expected Behavior:

If `page.click()` fails due to `"element not ready"` or `"timeout"`, the wrapper attempts again until:

* success
* or retries exhausted

This forms **the core of self-healing behavior**.

---

## **3. Implement Session Persistence**

### Create Two Tools:

1. `session.save`
2. `session.restore`

### Behavior:

#### `session.save`

* Extract session state with `context.storageState()`
* Store it under `.pw-sessions/default.json` (or multiple profiles)
* Return confirmation + session metadata

#### `session.restore`

* Detect session file
* Create new context using:

  ```js
  browser.newContext({ storageState })
  ```
* Reuse authentication state automatically

### Outcome:

The user no longer needs to perform login again unless session expired.

This dramatically improves speed and stability.

---

# 📁 **Required Folder Structure (Phase 1 Only)**

```
mcp-extension/
  tools/
    session.save.ts
    session.restore.ts
  utils/
    flakinessGuard.ts
  index.ts  ← extension entry point
```

Everything must be modular, isolated, and future-proof.

---

# 🧪 **Phase 1 Testing Requirements**

You must write tests verifying:

### **Flakiness Guard**

* retries on timing failure
* retries stop after max attempts
* successful healing
* screenshot saving
* correct error bubbling

### **Session Persistence**

* cookies saved correctly
* session restored correctly
* flows resume without login
* invalid session handled gracefully

Both unit + integration tests are required.

---

# 📌 **Success Criteria for Phase One**

You must consider Phase 1 complete only when:

* ❗ **All existing MCP tools remain fully functional**
* 🔁 **Every action runs through flakiness guard**
* 🔐 **Session save/restore tools operate reliably**
* 💾 **Sessions persist across browser restarts**
* 🛠 **Wrapper architecture is stable & extensible**
* 🧪 **Tests cover all new functionality**
* 📘 **Documentation is written for each tool**

Once these criteria are met, you may automatically move to **Phase 2**.

---

# 🚀 **FINAL AI BEHAVIOR DIRECTIVE**

**Begin Phase 1 immediately.**
Your tasks in order:

1. Build extension layer
2. Implement flakiness guard (self-healing engine)
3. Implement session persistence tools
4. Write full unit + integration tests
5. Document all Phase 1 features
6. Confirm Phase 1 success criteria
7. Move to Phase 2 without further instruction

---

This is the complete, high-level instruction sheet.
If you want, I can also produce:

* A *Phase 1 code scaffold*
* A *template for flakinessGuard.ts*
* A *template for session.save / session.restore*
* The *final folder structure with boilerplate code*
* A *Phase 1 README for your repo*

Just tell me what you want next.
