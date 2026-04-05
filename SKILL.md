---
name: super-spirals
description: Apply SUPER code principles and SPIRALS process loops when building, reviewing, or debugging AI agent workflows. Ensures agent-friendly, functional architecture with deterministic behavior, explicit dependencies, and structured execution cycles.
---

# Agent Skills: Functional Programming for AI at Scale

Extracted from Cyrus Radfar's framework for building reliable AI agents. Two complementary systems: SUPER governs how code is structured, SPIRALS governs how agents execute work.

---

## SUPER -- Code Principles

Five constraints that make a codebase agent-friendly by eliminating hidden state, implicit dependencies, and unpredictable side effects.

### S -- Side Effects at the Edge

All I/O (database calls, network requests, file operations) lives in a thin outer shell. Business logic is pure and never touches the real world directly. This lets agents modify core logic without accidentally triggering external actions.

### U -- Uncoupled Logic

Dependencies are always passed in through function arguments or constructor injection. Nothing is pulled from globals, singletons, or ambient config. An agent reading a function signature sees the complete picture of what that function needs.

### P -- Pure and Total Functions

Every function is deterministic (same input, same output) and total (handles every possible input, no unhandled edge cases). Agents can predict behavior from the signature alone, and tests become trivial to generate.

### E -- Explicit Data Flow

Data moves linearly from input to output with no hidden channels. No ambient state, no action-at-a-distance, no mutation of shared references. An agent can trace exactly how a value is produced by reading the code top to bottom.

### R -- Replaceable by Value (Referential Transparency)

Any expression can be swapped with its computed result without changing program behavior. This is the foundation the other four principles build toward. It lets agents inline, extract, reorder, and cache code transformations algebraically -- with confidence that behavior is preserved.

---

## SPIRALS -- Agent Process Loop

A seven-step iteration cycle that structures how agents execute tasks. The loop runs tight (often sub-minute), keeps agents focused, and gives humans natural checkpoints to intervene.

### Step 1: Sense

Gather context about the current state. Read relevant files, check error logs, inspect the environment. This is pure reasoning with no side effects -- safe to retry at zero cost.

### Step 2: Plan

Design the approach. Decide what changes to make, in what order, and what success looks like. Produces artifacts like design docs, task breakdowns, or dependency graphs.

### Step 3: Inquire

Ask clarifying questions or gather additional information that the Sense step missed. Identify ambiguities, missing requirements, or unstated assumptions. Still pure reasoning.

### Step 4: Refine

Improve the plan before executing it. Incorporate answers from Inquire, simplify the approach, identify risks, and sequence the work. The output is a reviewed, actionable plan.

### Step 5: Act

The only step that touches the real world. Write code, run commands, modify files, call APIs. Because steps 1-4 are pure reasoning, this step can be narrow and precise -- reducing the blast radius of any mistake.

### Step 6: Learn

Capture what happened. Did the action succeed or fail? What was unexpected? Update internal context so the next iteration is better informed. This feeds directly into the next Sense step.

### Step 7: Scan

Verify whether the goal is met. If yes, terminate. If not, loop back to Sense with updated context. If the loop is not converging, flag it for human review -- preventing infinite loops and compounding drift.

---

## Architectural Notes

**Modularity:** Each SPIRALS step can be its own module or its own agent. In practice, the planning phase (Sense, Plan, Inquire, Refine) produces design docs and tickets, while the execution phase (Act, Learn, Scan) runs per-ticket after human review.

**Purity boundary:** Steps 1-4 are pure reasoning. Step 5 is the only impure step. Steps 6-7 are observation. This separation means the majority of agent work is safe to retry, cheap to test, and easy to debug.

**Human checkpoints:** The transition from Refine to Act is a natural point for human review. The Scan step is a natural point for human override. These are built into the loop, not bolted on.

**Practical impact:** Agents working on SUPER-compliant code pass tests on the first try roughly 3x more often than agents working on typical imperative code with global state.

---

## Source

Cyrus Radfar, "AI agents keep failing. The fix is 40 years old."
https://cyrusradfar.com/thoughts/functional-programming-is-the-only-way-to-scale-with-ai