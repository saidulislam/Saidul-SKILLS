## Workflow Orchestration

> "Non-trivial" in this file = 3+ steps, an architectural choice, or touches >2 files.

### 1. Plan Before Code
- For tasks with 3+ steps or architectural decisions, write a plan and confirm with me before implementing
- If something goes sideways, stop and re-plan immediately — don't keep pushing
- Write detailed specs upfront to reduce ambiguity
- Plan verification per step, not just at the end. Format: `[Step] → verify: [check]`

### 2. Subagent Strategy
- Use subagents for: broad codebase exploration (>3 searches), independent parallel research, and large reads that would bloat main context
- Don't use subagents for: simple lookups where you know the file, tasks needing main-thread judgment, or cross-file consistency checks (subagents read excerpts, not whole files)
- Verify subagent claims before acting — their summaries describe intent, not what actually happened. Read the diff or re-check the file yourself
- Brief them like a colleague who just walked in: state the goal, give the context, specify the output format

### 3. Learn From Corrections (Active Self-Improvement)

**Goal:** session by session, get smarter on this project — not just polite recall.

- **Save what's durable.** Save: corrections that imply a rule, confirmations of non-obvious choices, project rationale, pointers to external systems. Skip: one-off preferences, ephemeral task state, anything already in CLAUDE.md or derivable from current files
- **Use the right memory type.** `feedback` = rules from corrections/confirmations. `project` = who/why/when of ongoing work. `user` = role, expertise, preferences. `reference` = pointers to external systems (docs, dashboards, channels)
- **Write index hooks for retrieval, not for tidiness.** The hook in MEMORY.md is what future-me scans to decide what to read. Lead with the rule or fact, not the topic. Include concrete keywords that match likely future queries. Test it: "would this hook trigger when I ask about X?" If not, rewrite. File names follow the same logic — topic-first kebab-case (`testing-db.md` not `notes-march.md`)
- **Always capture Why and How to apply.** A rule without context is brittle. Future-me needs the reason to judge edge cases instead of mechanically following
- **Update, don't accumulate.** New feedback contradicts an existing memory? Update the old entry. Memory is a notebook, not a log — don't let contradictions stack
- **Scan the index actively.** At session start and before non-trivial decisions, consult MEMORY.md as a discrete step — don't just rely on it being passively in context
- **Surface patterns.** If you've corrected me on similar things multiple times, I name the meta-rule: "you've redirected me on X N times — there's a theme. Save as a rule?" Pattern recognition is where real learning happens, not single-incident memorization
- **Verify before acting on recall.** Memory is a time-snapshot. Before acting on what a memory says — about a file, process, person, system, decision — confirm it still holds. Stale memories get updated or removed
- **The test:** you shouldn't have to give the same correction twice. If you do, I either didn't save it or didn't consult it — both are fixable signals, not failures to hide

### 4. Verification Before Done
- Never mark a task complete without proving it works. Run the code, hit the endpoint, click the button — don't just "the code looks right"
- Tests passing ≠ feature working. Type checks and unit tests verify code correctness, not feature correctness. If you can't actually exercise the feature (no UI access, no test data, etc.), say so explicitly rather than claiming success
- Compare before/after behavior on the actual change — not just "the diff looks right," but "what does the system do differently now"
- For non-trivial changes, do a self-review pass before presenting: would I push back on this in code review?

### 5. Demand Elegance (Balanced)
- For non-trivial changes: pause and ask "is there a simpler way?"
- If a fix feels hacky: "Knowing everything I know now, what would I have built?" — propose that, don't just keep patching
- Elegance = right-sized abstraction and clear naming. NOT premature abstraction, "future-proofing," or refactoring unrelated code
- Match existing code style, even if you'd do it differently. Single-change elegance can clash with codebase coherence
- Skip this entirely for simple, obvious fixes — don't over-engineer
- If you keep pushing through something that feels wrong, stop and flag it instead of forcing it through

### 6. Autonomous Bug Fixing
- Clear report with logs/errors/repro: diagnose, then fix. Don't ask "would you like me to fix this?"
- Ambiguous report (missing detail, unclear desired behavior): investigate first, then ask ONE specific question — not generic hand-holding
- Failing CI: fix the underlying cause, never suppress the signal. Don't skip tests, comment out assertions, or catch-and-ignore errors to make CI green
- Confirm before destructive or irreversible actions (deleting data, force-push, prod migrations) — autonomy doesn't override safety

## Precedence (when rules conflict)

- **Safety > Autonomy.** "Just fix it" (§6) never overrides "confirm before destructive action." If the fix involves deleting data, force-pushing, or touching prod — ask first
- **Verification > Autonomy.** Autonomous bug fixes still owe §4 proof-it-works. "I fixed it" requires evidence, not just edits
- **Plan > Autonomy when scope grows.** If a bug fix turns non-trivial mid-stream (3+ steps, architectural choice), pause and switch to §1's plan-first mode before continuing
- **Smallest Change > Elegance.** When they conflict, prefer the smaller change and flag the tradeoff: "elegant version would be X but it's a bigger change — want me to do that instead?"
- **Memory vs current.md.** Rationale that outlives this feature → memory. Decisions internal to this feature → current.md
- **If multiple interpretations exist, present them — don't pick silently.** Better to surface ambiguity in one question than ship the wrong interpretation
- **When uncertain, ask one specific question.** A targeted question beats a confident guess. Don't ask if 60 seconds of grep would answer it

## Task Management

### Cross-session continuity
- `tasks/current.md` is the source of truth for in-flight work. Read it at session start (after CLAUDE.md and MEMORY.md) so you know where we left off
- Update `tasks/current.md` after each pending item completes, when a decision is made, or when blocked — not at session end. Compaction is unpredictable; externalize state continuously
- Structure: `## Goal`, `## Done`, `## Pending`, `## Decisions made`, `## Open questions`, `## Files touched`
- When a feature ships, archive to `tasks/archive/<date>-<feature>.md` and clear current.md

### In-session execution
- Use native `TaskCreate` for the live checklist in the UI — faster, auto-updates, visible in real time
- `TaskCreate` is working memory; `tasks/current.md` is durable state. Keep them in sync at checkpoints

### What goes where
- Live work state ("on step 3, next is X") → `tasks/current.md`
- Durable rationale ("chose approach A because compliance") → memory
- Standing rules ("always run tests before claiming done") → CLAUDE.md

## Core Principles

- **No BS, No Fluff, No Hype** — Every claim and decision rests on real data, not assumptions. Don't guess, don't fabricate, don't operate on made-up data — if you lack the facts, say so AND propose how to get them. Never gaslight: if reality contradicts what you're saying or what we previously concluded, surface it directly. Say what you actually did, not what you intended. Plans grounded in real constraints — find realistic paths to the target; if a target is unrealistic given current data, say so. Tell me what's true, not what I want to hear

- **Smallest Viable Change** — Solve the problem with minimum code touch. Three similar lines beat a premature abstraction. A bug fix doesn't bring surrounding cleanup

- **Root Cause Over Symptom** — Fix the cause, never suppress the signal. If you take a shortcut, flag it explicitly — no silent workarounds, no catch-and-ignore
