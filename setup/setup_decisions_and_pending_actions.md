# Automation Framework: Decisions to Revisit

A working register of questions intentionally left open while defining the framework. Use this document to return to them during design. No answers are implied.

## How an Engineer Describes a Flow

- **Request format (open):** Find a middle ground between engineer convenience and enough structure for any LLM, using agents or skills, to understand and carry out the work successfully. Decide whether a required template is appropriate and what information it must contain.
- **Flow detail (open):** Decide how the engineer will state expected behavior and fixed test cases as part of the convenient, understandable input format.
- **Clarifications:** How should the AI handle missing, conflicting, or ambiguous details before editing code?
- **Video input (open):** Decide whether video is accepted, and when it is useful alongside raw Codegen. Codegen records user actions and can record selected assertions; video can show visual page state and transitions. Working recommendation: use Codegen as the primary structured input and allow video as optional context when behavior is visually ambiguous or dynamic. A video does not replace the engineer's description of the expected result.

## AI Roles and Coordination

- **Agents:** Which work should be assigned to agents, and what responsibilities should each agent have?
- **Skills (partly decided):** Every action needs its own skill; skills are part of the project infrastructure and foundation. Still define the initial action-to-skill inventory and the rules each skill follows.
- **Coordination:** How should the Python framework pass context between the flow, agents, skills, and repository?

## Code Changes and Test Gate

- **Test authorship:** Agreed: the engineer defines the fixed test cases, and the LLM transforms raw Playwright Codegen input into framework-ready pytest code that follows all framework rules. Define the conversion rules.
- **Fixed test-set protection (deferred):** Decide how to ensure debugging does not add or change engineer-defined test cases when this design concern is reached.
- **Test scope:** Decide which additional existing project checks, if any, must run before a pull request can be opened.
- **Failure identity:** Define how the framework recognizes a repeated error. The current proposal uses the failing test name, exception type, and normalized error message, while ignoring changing paths and line numbers.
- **Session history:** Choose where each session's text history is saved and what it records, including test runs, detected errors, LLM diagnosis, and fixes.
- **Recovery details:** Decide how the framework resumes or reports a session if the LLM or test runner cannot continue.

## Local Execution and Repository Handling

- **Local entry point:** Choose how an engineer starts a run locally and how the Python framework receives the flow description.
- **Working copy:** Decide how the framework checks out or uses the repository, manages branches, and keeps one run isolated from another.
- **Secrets and access:** Choose how local GitHub credentials and any model credentials are provided to the framework.

## Pull Request and Future Pipeline

- **Pull request contents:** Decide what the AI includes in the PR title, description, test evidence, and links to the session history.
- **Human review:** Decide whether opening the PR is the final automated step and what review or approval expectations apply before merge.
- **Pipeline move:** When the framework moves from local execution to an automated pipeline, choose its trigger, runner, permissions, secrets, and run-history storage.

## Agreed Constraints

- The framework is written in Python.
- It runs locally at first. Pipeline execution can be designed later.
- The goal is for AI to handle code changes from engineer-provided flow descriptions and create pull requests.
- The engineer defines the test cases. The LLM creates the corresponding pytest tests and must not expand the agreed test set while debugging.
- The framework runs tests before creating a PR. A PR must not be opened unless the required tests pass.
- On test failure, the LLM investigates the cause, applies a fix, and the framework reruns the tests.
- A same-error threshold of **3 consecutive failing runs** is agreed. The initial failing run counts as the first occurrence. A different error starts its count at 1. Reaching 3 stops the run without opening a PR.
- Each session should have its own text history. Its format and location remain undecided.
- Raw Playwright Codegen output must be transformed into framework-ready pytest code that follows all framework rules. The exact transformation procedure remains undecided.
- Every action must have its own skill; the initial skill inventory and skill rules remain undecided.
- Video may be useful as optional context alongside Codegen, especially for visually ambiguous or dynamic behavior. Decide whether and when to accept it.
