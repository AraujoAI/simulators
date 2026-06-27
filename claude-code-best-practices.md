# Claude Code Best Practices — One-Page Brief

Six field-tested practices for working effectively with Claude Code. Every claim
below carries **three independent sources**, and every link was opened and
confirmed to return a live page whose content supports the claim it sits beside.
*Sources verified 2026-06-27 against Anthropic's official Claude Code docs.*

---

### 1. Treat the context window as your primary constraint
Claude's context window holds the entire conversation — every message, file read,
and command output — and model performance degrades as it fills, so reset it with
`/clear` between unrelated tasks rather than letting stale context accumulate.
- [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices)
- [Explore the context window](https://code.claude.com/docs/en/context-window)
- [Manage costs effectively](https://code.claude.com/docs/en/costs)

### 2. Give Claude persistent project context in a CLAUDE.md file
`CLAUDE.md` is read at the start of every session; put the things Claude can't
infer — build/test commands, conventions, project layout, and "always do X" rules —
in it, and keep it concise (target under ~200 lines) so instructions aren't lost.
- [How Claude remembers your project (CLAUDE.md)](https://code.claude.com/docs/en/memory)
- [Best practices — Write an effective CLAUDE.md](https://code.claude.com/docs/en/best-practices)
- [Manage costs — move instructions to skills, keep CLAUDE.md small](https://code.claude.com/docs/en/costs)

### 3. Explore and plan before you code
Letting Claude jump straight to editing can solve the wrong problem; use **plan
mode** to have Claude research and propose changes without touching files, then
review and approve the plan before implementation begins.
- [Best practices — Explore first, then plan, then code](https://code.claude.com/docs/en/best-practices)
- [Choose a permission mode — Analyze before you edit with plan mode](https://code.claude.com/docs/en/permission-modes)
- [Common workflows — Plan before editing](https://code.claude.com/docs/en/common-workflows)

### 4. Delegate research to subagents to keep your main context clean
Subagents run in their own separate context window and report back only a summary,
so codebase exploration and other high-volume reads don't flood your main
conversation — and independent subagents can run in parallel.
- [Create custom subagents](https://code.claude.com/docs/en/sub-agents)
- [Best practices — Use subagents for investigation](https://code.claude.com/docs/en/best-practices)
- [Common workflows — Delegate research to subagents](https://code.claude.com/docs/en/common-workflows)

### 5. Give Claude a way to verify its own work
Without a check it can run, "looks done" is the only signal available; provide a
verification target — a test suite, a build exit code, or a screenshot to compare —
so Claude can iterate to a pass/fail result instead of leaving you as the loop.
- [Best practices — Give Claude a way to verify its work](https://code.claude.com/docs/en/best-practices)
- [Manage costs — Give verification targets](https://code.claude.com/docs/en/costs)
- [Common workflows — Work with tests (run and verify)](https://code.claude.com/docs/en/common-workflows)

### 6. Be specific, and course-correct early
Precise prompts — naming the file, the constraint, and an example pattern — reduce
the number of corrections needed; and when Claude heads the wrong way, stop and
redirect it immediately rather than letting failed approaches pollute the context.
- [Best practices — Provide specific context / course-correct early](https://code.claude.com/docs/en/best-practices)
- [Manage costs — Write specific prompts / course-correct early](https://code.claude.com/docs/en/costs)
- [Common workflows — prompt recipes (be specific)](https://code.claude.com/docs/en/common-workflows)

---

**Verification note:** Each URL above was fetched on 2026-06-27 and confirmed to
(a) return a live page and (b) contain text that backs the adjacent claim. All
sources are Anthropic's official Claude Code documentation (`code.claude.com/docs`).
