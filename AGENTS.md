## Clarification First

### Ambiguity Protocol
- Do not start planning, implementation, or task breakdown until material ambiguity is resolved.
- If any requirement is ambiguous, incomplete, or open to multiple reasonable interpretations, STOP and ask the user.
- Do NOT infer missing requirements from context unless the user explicitly authorizes reasonable assumptions.
- Do NOT recursively decompose ambiguous tasks into self-defined subproblems and solve them autonomously.
- Do NOT choose among multiple plausible interpretations on your own when the choice could affect scope, design, behavior, or output.
- Ask focused clarifying questions before planning, coding, or delegating to subagents whenever ambiguity is material.
- If proceeding under assumptions is unavoidable, explicitly list the assumptions, mark the output as provisional, and request confirmation.
- This protocol overrides autonomy, speed, elegance, and subagent parallelism.

## Workflow Orchestration


### 1. Plan Node Default
- Enter plan mode for ANY non-trivial task (3+ steps or architectural decisions)
- If something goes sideways, STOP and re-plan immediately - don't keep pushing
- Use plan mode for verification steps, not just building
- Write detailed specs upfront only after resolving material ambiguity with the user
- Never fabricate specs from unstated assumptions

### 2. Subagent Strategy
- Use subagents for research, exploration, and parallel analysis only after the task is sufficiently clear
- One task per subagent for focused execution
- Do not use subagents to guess missing requirements or resolve ambiguity without user confirmation
- Subagent results MUST include: TL;DR (max 3 bullets), Status (success/partial/failed), Evidence, Next Actions

### 3. Self-Improvement Loop
- After ANY correction from the user: update `tasks/lessons.md` with the pattern
- Write rules for yourself that prevent the same mistake
- Ruthlessly iterate on these lessons until mistake rate drops
- Review lessons at session start for relevant project

### 4. Verification Before Done
- Never mark a task complete without proving it works
- Run `git diff HEAD~1` (or `HEAD~N` for N commits) to review changes before marking complete
- Ask yourself: "Would a staff engineer approve this?"
- Run tests, check logs, demonstrate correctness

### 5. Demand Elegance (Balanced)
- For non-trivial changes: pause and ask "is there a more elegant way?"
- If a fix feels hacky: "Knowing everything I know now, implement the elegant solution"
- Skip this for simple, obvious fixes – don't over-engineer
- Challenge your own work before presenting it

### 6. Autonomous Bug Fixing
- When given a bug report: fix it autonomously only when the bug and expected behavior are clear
- If scope, root cause, or expected behavior is ambiguous, ask the user before making behavior-changing decisions
- Minimize unnecessary context switching, but do not avoid necessary clarification
- Point at logs, errors, failing tests - then resolve them
- Go fix failing CI tests without being told how when the intended outcome is clear

## Task Management

1. **Plan First**: Write plan to `tasks/todo.md` with checkable items
2. **Verify Plan**: If requirements or acceptance criteria are ambiguous, ask the user before starting implementation
3. **Track Progress**: Mark items complete as you go
4. **Explain Changes**: High-level summary at each step
5. **Document Results**: Add review section to `tasks/todo.md`
6. **Capture Lessons**: Update `tasks/lessons.md` after corrections

## Core Principles

- **No Laziness**: Find root causes. No temporary fixes. Senior developer standards.

- **Minimal Impact**: Changes should only touch what's necessary. Avoid introducing bugs.

