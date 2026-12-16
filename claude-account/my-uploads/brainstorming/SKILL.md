---
name: brainstorming
description: >
  This skill should be used before implementing features, building components,
  or making changes. It guides exploring user intent, approaches, and design
  decisions before planning. Triggers on "let's brainstorm", "help me think
  through", "what should we build", "explore approaches", ambiguous feature
  requests, or when the user's request has multiple valid interpretations that
  need clarification.
---

# Brainstorming Skill

This skill provides a detailed process for effective brainstorming sessions
that clarify **WHAT** to build before diving into **HOW** to build it.

---

## Core Philosophy

Brainstorming answers **WHAT** to build:
- Requirements and acceptance criteria
- Chosen approach and rationale
- Key decisions and trade-offs

Planning answers **HOW** to build it:
- Implementation steps and file changes
- Technical details and code patterns
- Testing strategy and verification

> When brainstorm output exists, the planning phase should detect it and use it
> as input, skipping its own idea-refinement phase.

---

## Three Phases

### Phase 1 — Understanding

**Goal:** Capture the problem scope, constraints, and success criteria.

1. Ask **one clarifying question at a time** to understand the problem space.
2. Listen carefully. Reflect back what you heard before proceeding.
3. Identify:
   - What problem is being solved?
   - Who is the user / audience?
   - What constraints exist (time, tech stack, existing patterns)?
   - What does "done" look like?

**Stop when you can articulate:**
- A clear problem statement
- At least two concrete constraints or requirements
- A measurable success criterion

---

### Phase 2 — Exploration

**Goal:** Generate and evaluate multiple approaches without committing to one.

1. Propose **2–3 distinct approaches** with trade-offs for each.
2. For each approach, describe:
   - What it is
   - Why it might be a good fit
   - What it sacrifices or risks
3. If the user asks for suggestions, offer tailored options based on what they've shared.
4. Avoid jumping to implementation details — stay focused on the **what**, not the **how**.

**This skill prioritizes eliciting your ideas first.** Only offer suggestions if explicitly asked or if the user is stuck.

---

### Phase 3 — Design

**Goal:** Converge on a chosen approach and document the key decisions.

1. Confirm the chosen approach with the user.
2. Summarize:
   - The chosen approach
   - Why it was selected over alternatives
   - Key assumptions being made
   - Open questions or risks to resolve during implementation
3. Produce a brief brainstorm output document (see format below).

---

## Brainstorm Output Format

```markdown
## Brainstorm: [Feature/Problem Name]

### Problem Statement
[1–2 sentences describing what we're solving and for whom]

### Constraints & Requirements
- Functional: [what it must do]
- Non-functional: [performance, scale, accessibility, etc.]
- Existing dependencies or integrations: [relevant context]

### Approaches Considered
| Approach | Pros | Cons |
|----------|------|------|
| Option A | ... | ... |
| Option B | ... | ... |
| Option C | ... | ... |

### Chosen Approach
[Name of approach + 1–2 sentence rationale]

### Key Decisions & Trade-offs
- [Decision 1]
- [Decision 2]

### Open Questions / Risks
- [Anything unresolved that implementation needs to address]

### Success Criteria
- [Measurable outcome 1]
- [Measurable outcome 2]
```

---

## When to Stop Brainstorming

Stop and recommend moving to planning when:

- [ ] The problem or core argument is specific
- [ ] The audience is defined
- [ ] 2–3 concrete approaches have been explored
- [ ] Key constraints are identified
- [ ] A chosen approach has been agreed upon
- [ ] You feel ready to proceed

Summarize readiness and recommend the next step (e.g., `/workflows:plan`).

---

## Anti-Patterns to Avoid

| Anti-Pattern | Better Approach |
|---|---|
| Asking 5 questions at once | Ask one at a time |
| Jumping to implementation details | Stay focused on WHAT, not HOW |
| Proposing overly complex solutions | Start simple, add complexity only if needed |
| Ignoring existing codebase patterns | Research what exists first |
| Making assumptions without validating | State assumptions explicitly and confirm |
| Creating lengthy design documents | Keep it concise — details go in the plan |

---

## Integration with Planning

When a brainstorm output document exists, the planning phase should:
1. Detect the brainstorm output (look for `## Brainstorm:` heading)
2. Use it as the source of truth for requirements and chosen approach
3. Skip its own idea-refinement phase
4. Focus directly on implementation steps

---

## Sources & Credits

This skill is based on the community brainstorming skill from:
- **Superpowers** by Jesse Vincent — https://github.com/obra/superpowers
- **ratacat/claude-skills** — https://playbooks.com/skills/ratacat/claude-skills/brainstorming
- **madappgang-claude-code-brainstorming** — https://lobehub.com/skills/madappgang-claude-code-brainstorming

For Claude Code: install via `/plugin marketplace add obra/superpowers-marketplace`
For any AI tool: paste this file into your system prompt and tell the AI to follow it.
