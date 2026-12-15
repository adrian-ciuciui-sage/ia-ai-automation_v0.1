# Automation Framework Architecture

## Purpose of this document

This is the working draft of a regular framework run. It records the workflow discussed so far and separates agreed behavior from details that still need decisions. Step 4, conventions and tools, remains in progress; this document does not mark it complete.

## Regular flow

```mermaid
flowchart TD
    A[Engineer describes flow and expected behavior] --> B[Provide raw Playwright Codegen recording when used]
    B --> C[Start local Python framework session]
    C --> D[AI follows framework rules and the skill for this action]
    D --> E[Create framework-ready pytest from engineer-defined cases and Codegen when provided]
    E --> F[Make application code changes]
    F --> G[Run the fixed pytest set]
    G --> H{All required tests pass?}
    H -- Yes --> I[Prepare and open pull request]
    I --> J[End session and retain session history]
    H -- No --> K[Identify the failing error]
    K --> L{Same error as previous failed run?}
    L -- Yes --> M[Increase consecutive count]
    L -- No --> N[Set this error count to 1]
    M --> O{Has this error occurred 3 consecutive times?}
    N --> O
    O -- Yes --> P[Stop; do not open pull request]
    O -- No --> Q[LLM investigates and attempts a code fix]
    Q --> G
    P --> J
```

## Agreed behavior

1. The engineer defines the requested flow and fixed test cases. The exact input format is still under discussion.
2. Raw Playwright Codegen output is transformed into framework-ready pytest code that follows the framework rules.
3. Each framework action has its own skill. Skills are part of the project infrastructure and foundation.
4. The framework is written in Python and runs locally first.
5. The required pytest set runs before pull-request creation. A pull request is opened only after the required tests pass.
6. After a failed run, the LLM investigates the cause, attempts a fix, and the framework reruns the tests. The agreed test set remains fixed during debugging; its protection mechanism is deferred for later discussion.
7. A failure is counted per test run. The same error in three consecutive runs stops the workflow without a pull request. A different error begins its consecutive count at one.
8. Each session should have its own text history. Its storage format, location, and exact contents remain undecided.

## Details still open

1. The engineer input format and required fields, including how to balance convenience with reliable LLM interpretation.
2. Whether video should be accepted as optional context alongside Codegen.
3. The exact Codegen-to-pytest conversion procedure and the conventions the output must follow.
4. The initial skill inventory and the boundary of each action-specific skill.
5. Agent responsibilities and how the Python framework passes context to agents and skills.
6. Session-history format and storage, repository and branch handling, pull-request contents, and other items in `setup_decisions_and_pending_actions.md`.

This draft should be refined during Step 5 after Step 4 is settled.
