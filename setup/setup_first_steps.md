# Setup First Steps

This document records the setup plan, the work and design discussions completed so far, and the current decisions. It records actions as well as conclusions so the project history can be followed without relying on chat context.

## Current position

**Current step: 4 — Settle the framework conventions and tools.** This step is still in progress. We will not move to Step 5 until its conventions and tools have been settled. The project is focused on creating the framework infrastructure; selecting or building a particular automation flow is not the current goal.

## Plan and work history

### 1. Set up and publish the repository — ~~complete~~

**Goal:** Establish the project’s Git home and make the repository publicly accessible.

**Iterations and actions**

1. Identified `C:\Intacct\Repos\ia-ai-automation_v0.1` as the location for the new automation project. At that point it was a folder, not yet a repository; we clarified that the repository should be established before building the project framework.
2. Initialized the local Git repository and established `main` as the working branch.
3. Agreed that project agents should be public as part of the project, then clarified that the entire automation repository—not only the skills—should be public.
4. Created and published the GitHub repository `adrian-ciuciui-sage/ia-ai-automation_v0.1` as public, and pushed the local project history.
5. Added project-local skills under `.agents/skills/`: `grill-with-docs`, `grilling`, and `domain-modeling`. The upstream `grill-with-docs` material was adapted with a Codex wrapper for use in this repository.
6. Created `setup/setup_decisions_and_pending_actions.md`. The initial Word document was changed to Markdown to make it easier to maintain alongside the project.
7. Created this setup plan in `setup/setup_first_steps.md` and committed it to the repository.

**Current result:** A public GitHub repository exists, with the setup documents and initial project-local skills tracked in Git.

### 2. Define the framework purpose — ~~complete~~

**Goal:** Agree what the project is intended to provide before choosing implementation details.

**Iterations and actions**

1. Clarified that the project’s main purpose is to create an automation framework and its infrastructure, rather than to focus on test automation as the product.
2. Described the intended working relationship: an engineer provides the flow and expected behavior; AI handles the code work using the framework; the resulting changes are proposed through a pull request.
3. Clarified that AI is expected to handle code creation. Engineers provide the flows they want implemented, rather than writing the implementation themselves.
4. Agreed that required tests must pass before the framework opens a pull request. A failing run must not produce a pull request.
5. Clarified the balance of roles: the engineer defines the flow and test cases; the LLM creates the corresponding test code and implementation changes. The test set is fixed by the engineer’s description and should not grow during debugging.

**Current result:** The project is a framework for guiding AI through engineer-defined automation work, applying code changes, running the required tests, and opening a pull request only after the test gate passes.

### 3. Choose the initial runtime and language — ~~complete~~

**Goal:** Choose where the first version runs and which language is used to build it.

**Iterations and actions**

1. Considered local execution, GitHub Actions, and a hosted setup as possible starting points.
2. Discussed GitHub Actions usage and cost in the context of a Free account.
3. Clarified that the project should run locally first. Moving execution to a pipeline is a future direction, not a prerequisite for the initial framework.
4. Chose Python as the project language.

**Current result:** The initial framework will be Python software that runs locally. Pipeline execution can be addressed after the local framework exists.

### 4. Settle the framework conventions and tools — in progress

**Goal:** Decide how engineer-provided flow information becomes consistent, framework-ready work, and which tools and rules govern that conversion.

**Iterations and actions**

1. Discussed whether engineers should provide a free-form description or use a structured format. A standard format was suggested, but its contents and whether it is mandatory have not been decided.
2. Considered a video of the flow as possible supporting context.
3. Considered Playwright Codegen recordings as another source of flow information. Reviewed an example of raw generated Playwright code and clarified that captured steps are raw material: they must be processed and adapted to the framework before being used.
4. Clarified that the engineer defines the expected flow and fixed test cases. The LLM creates the corresponding pytest code and performs implementation/debugging work under the framework’s rules.
5. Agreed that debugging must not silently add or change test cases. The exact mechanism for preserving and checking the fixed test set is still undecided.
6. Agreed that project needs should have corresponding, specific skills, and that those skills must follow the project’s framework-specific code and conventions.
7. Reaffirmed the framework design principle: each activity should have one prescribed method, to reduce variation and improve consistency.
8. The engineer input format needs more discussion to find a workable middle ground between ease of use and enough structure for any LLM, guided by agents or skills, to carry out the work successfully.
9. Agreed that raw Playwright Codegen output is to be transformed into framework-ready pytest code that follows all framework rules. The exact transformation rules remain to be defined.
10. Agreed that every action needs its own skill; skills are part of the project infrastructure and foundation. The exact action-to-skill inventory remains to be defined.
11. Discussed whether a video adds useful context alongside Codegen. Codegen records actions and can record selected assertions; a video can add visual context about page state and transitions. Video's role in the project remains open.
12. Deferred deciding how to preserve the fixed test set during debugging. Track this in `setup/setup_decisions_and_pending_actions.md` and revisit it when we reach that design concern.

**Current result:** Step 4 remains in progress. The input format needs a convenience-versus-clarity discussion. Raw Codegen must become framework-ready pytest under the framework rules, and every action must have its own skill. The exact Codegen conversion rules, initial skill inventory, and whether videos should be accepted as optional context remain open. Fixed-test-set enforcement is explicitly deferred.

### 5. Design the framework architecture — next step

**Goal:** Define the single prescribed path from an engineer’s flow description to a reviewed pull request.

**Iterations and actions**

1. Sketched the intended sequence: engineer describes a flow → AI/agents/skills interpret it → code changes are made → the created tests run → a pull request is opened.
2. Added a test gate to the sequence: tests must pass before a pull request is created.
3. Added a failure-recovery loop: when a test run fails, the LLM investigates the failure, looks for its cause, attempts a fix, and the framework reruns the tests.
4. Set the repeated-error stopping rule: three consecutive failed runs with the same error stop the process. A test-run failure counts as a failure; the first occurrence counts toward three; a different error starts a new count at one.
5. Identified a need to retain information for each session. A separate text history file per session was proposed; its format, location, and exact contents remain open.
6. Agreed that the framework should combine deterministic framework code with project-specific skills, with one prescribed way of performing each activity.

**Current result:** The workflow shape and failure threshold are agreed. The architecture still needs concrete component boundaries, data passed between components, session-history design, Git/GitHub handling, and the rules that make each activity follow one prescribed path.

### 6. Build the framework foundation — not started

**Goal:** Turn the agreed architecture into the initial Python project structure and core framework components.

**Iterations and actions**

- No framework runtime or architecture implementation has been started yet. The work so far has established the repository, setup records, initial skills, and design constraints.
- This step depends on completing enough of Step 5 to make the foundation implementable without guessing at its interfaces.

**Current result:** Pending architecture decisions and implementation.

### 7. Verify the framework foundation — not started

**Goal:** Confirm that the framework’s agreed infrastructure works as designed once it has been built.

**Iterations and actions**

- No framework verification has been performed because the framework foundation does not exist yet.
- This is verification of the framework workflow and its safeguards, not a shift in project focus toward building a test-automation product.

**Current result:** Pending implementation. Verification scope should follow the architecture and the decisions recorded in `setup/setup_decisions_and_pending_actions.md`.

## Agreed test-failure behavior

- The engineer’s description defines the test cases; the LLM creates their corresponding pytest code.
- Each test run that fails counts as one failure occurrence.
- The LLM investigates the failure, attempts to fix the cause, and the framework reruns the tests.
- The same error appearing in three consecutive failed runs stops the workflow. The first failed run counts as occurrence one.
- If a different error appears, its consecutive count starts at one.
- When the threshold is reached, the workflow stops and no pull request is opened.
- Each session should have its own text history. The details remain open and are tracked in `setup/setup_decisions_and_pending_actions.md`.
