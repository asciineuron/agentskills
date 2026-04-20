---
name: resolve-issue
description: Independently resolve issues in a codebase. Use when the user provides a problem description and a way to test the fix. This skill guides the agent through investigation, planning, implementation, and verification.
disable-model-invocation: true
---

# Resolve Issue Skill

This skill provides a structured workflow for independently resolving codebase issues and new features.

## Workflow

Follow these steps strictly. Do not skip steps or proceed to the next phase without completing the current one and obtaining necessary user approvals.

### 1. Initialization
- **Inputs**: Ensure you have received:
    1. A description of the problem (symptoms, possible causes, places to look).
    2. Instructions on how to test if the issue is resolved.
- **Isolation**: Create a new branch from the project's main branch to isolate changes. 
    - Use a descriptive branch name (e.g., `fix/<description-of-issue>`).
    - **Crucial**: Do not change any files during this phase.

### 2. Investigation
- **Deep Dive**: Explore the codebase to understand the root cause.
    - Use `grep`, `find`, and `read` to examine relevant files.
    - Verify the user's symptoms by attempting to reproduce the issue.
    - If the user's explanation seems incomplete or incorrect, investigate further to form your own understanding of the nuance.
- **Goal**: Reach a point where you can explain *why* the issue is happening and *how* it can be fixed.

### 3. Analysis and Planning
- **Analysis Report**: Create a detailed report containing:
    - **Problem Statement**: Your refined understanding of the issue.
    - **Root Cause**: Technical explanation of why the bug exists.
    - **Impact**: What parts of the system are affected.
- **Implementation Plan**: Create a detailed checklist of steps to fix the issue.
- **Approval**: Present both the Analysis Report and Implementation Plan to the user. **Stop and wait for the user to confirm or adjust the plan.**

### 4. Implementation
- **Execution**: Begin implementing the plan.
- **Tracking**: Check off each item in the implementation plan as you complete it.
- **Iterative Fix**: If you encounter unexpected issues, update the plan and notify the user if significant changes are needed.

### 5. Verification
- **Double Checking**: Review the code changes you made to ensure everything is complete and correct. If the project provides build instructions, make sure your changes compile correctly.
- **Testing**: Test the fix using the provided test instructions.
- **Playtesting**: If the fix requires manual verification (UI changes, complex flows), stop and ask the user to manually verify the changes.
- **Confirmation**: Ensure the issue is fully resolved and no regressions were introduced.

### 6. Review
- **Staging**: Git stage all relevant changes. Do not add changes that aren't part of this issue.
- **No Commit**: Do NOT commit the changes yet.
- **Code Review**: Inform the user that the fix is ready and ask for a code review.

### 7. Finalization
- **Commit**: Once the user approves the changes, commit the staged changes with a descriptive commit message (include a short body). Switch back to the main branch and merge the completed branch in.
- **Resolution Report**: Update the Analysis Report from Step 3 to include:
    - **Resolution**: A detailed description of the final fix implemented.
    - **Verification Results**: How the fix was verified.
    - **Git Commit**: The git commit information for the fix.
- **Export**: Write the final report to a file named `<description-of-issue>-issue-resolution-report.md` in the project's root directory.
- **Cleanup**: Notify the user that the issue is resolved and the report is available.
