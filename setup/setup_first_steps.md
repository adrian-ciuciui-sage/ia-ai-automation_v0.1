# Setup First Steps

## Current step: Design the framework architecture

The project is at the architecture-design stage. The framework should give each activity one prescribed way to work. Framework code will enforce deterministic conventions, and project-specific skills will direct the LLM.

## Plan

1. **Set up and publish the repository — complete.** Initialize local Git and publish the repository publicly on GitHub.
2. **Define the framework purpose — complete.** Engineers describe the flows they need. AI handles the code changes and opens a pull request.
3. **Choose the initial runtime and language — complete.** Start by running locally. Use Python. Pipeline automation can come later.
4. **Settle the framework conventions and tools — in progress.** Playwright Codegen can capture browser steps. Its raw output must be processed and adapted to the framework. The engineer defines the test behavior. The framework-adapted pytest tests must pass before a pull request is opened.
5. **Design the framework architecture — current focus.** Define the single prescribed flow from engineer input, through AI-assisted code changes and testing, to pull-request creation. Framework code enforces the process, while project-specific skills guide the LLM for each project need.
6. **Build the framework foundation.** Create the Python project structure and implement the agreed workflow.
7. **Verify the framework.** Confirm it can process a flow, make code changes, run the defined tests, handle repeated failures, and open a pull request only after tests pass.

## Agreed test-failure rule

A test run that fails counts as one occurrence. If the same error appears in three consecutive runs, the framework stops without opening a pull request. A different error starts its count at one. The LLM investigates failures and attempts fixes before each rerun.