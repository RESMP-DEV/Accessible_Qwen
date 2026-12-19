<!-- openrabbit:review-template v1 -->
# Review rules for RESMP-DEV/Accessible_Qwen

## What matters

- The tree is a README, a `.gitignore` and the `grpo_accessibility_project/` directory; it names no build or test manifest.
- The README is a title only, so a change is judged on the files it adds under `grpo_accessibility_project/`.

## Blocking

- A change that adds a build or test manifest without adding the command that runs it to the README.
- A change that adds a file outside `grpo_accessibility_project/` without a line in the README naming it.

## Accepted

- The absence of a build step, a test tree, and README prose is the current state, not a defect introduced by a change.

## Severity calibration

- **critical:** Data loss, a credential or private data leaking, a guard bypassed.
- **high:** A contract the repository depends on is broken.
- **medium:** A real gap that does not break the contract: a missing test, a missing co-change.
- **low:** Clarity and maintainability with no behavioral defect.

## Verification

- The repository names no test command; the PR body records the exact command run and its exit code.
