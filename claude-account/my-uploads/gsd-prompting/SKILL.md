---
name: gsd-prompting
description: A meta-prompting and spec-driven development system inspired by the Get Shit Done (GSD) framework. Use this skill when the user wants to plan, spec out, or build a complex feature or project using structured prompts. Trigger for "plan this feature", "spec this out", "help me build this properly", "create implementation plan", "write a comprehensive prompt", "context engineering", "spec-driven development", multi-step builds, large feature implementations, or when the user needs structured engineering prompts for AI coding agents. Also use when the user says "GSD", "get shit done", or needs help turning vague ideas into actionable build specs.
---

# GSD: Spec-Driven Development & Context Engineering

A lightweight but powerful system for turning ideas into well-structured implementation specs. Inspired by the [Get Shit Done](https://github.com/gsd-build/get-shit-done) framework.

## Core Philosophy

The complexity is in the system, not in your workflow. GSD solves **context rot** — the quality degradation that happens as an AI agent fills its context window. It does this by giving the agent everything it needs in a single, well-structured prompt.

**Key principles:**
- One comprehensive spec per feature (not scattered instructions)
- Spec includes recon, data model, API, UI, RLS, and QA in one doc
- Simple commands, powerful execution
- No enterprise theater — just effective building

## The GSD Workflow

### Phase 1: Clarify Intent

Before writing any code, answer:

1. **What** are we building? (Feature name + one-line description)
2. **Why** does it matter? (User problem it solves)
3. **Who** uses it? (User roles / personas)
4. **What's the scope?** (MVP boundaries — what's in, what's out)
5. **What exists already?** (Current state of codebase, schemas, APIs)

### Phase 2: Write the Spec

Structure your spec as a single comprehensive document:

```markdown
# Feature: [Name]

## Context
- What exists today
- What the user wants
- Key constraints

## Reconnaissance (Read-Only Scan)
Before making ANY changes, scan:
- [ ] Current schema (tables, columns, types, constraints)
- [ ] Current RLS policies
- [ ] Current API routes / edge functions
- [ ] Current UI components related to this feature
- [ ] Current types / interfaces

## Data Model
### New Tables
- table_name: columns, types, constraints, indexes
### Modified Tables
- table_name: what changes and why

## API / Edge Functions
### New Endpoints
- POST /api/feature — what it does, params, response
### Modified Endpoints
- PATCH /api/existing — what changes

## UI / UX
### New Components
- ComponentName: what it renders, props, behavior
### User Flow
1. User does X → sees Y
2. User clicks Z → API call → result

## RLS Policies
- Policy name: who can do what, SQL expression

## Migration Plan
1. Step-by-step database changes
2. Rollback strategy

## QA Checklist
- [ ] Happy path works
- [ ] Edge cases handled
- [ ] Permissions enforced
- [ ] Error states covered
- [ ] Mobile responsive (if applicable)
```

### Phase 3: Execute

Feed the spec to your coding agent (Claude Code, Cursor, etc.) in a single message. The agent has full context and can execute without asking clarifying questions.

### Phase 4: Verify

Run through the QA checklist. Fix issues. Ship.

## Spec Templates

### Template: Database Feature

```markdown
# Feature: [Name]

## Recon
Scan these files/tables before any changes:
- `supabase/migrations/`
- Tables: [list]
- RLS policies on: [list]

## Schema Changes
```sql
CREATE TABLE feature_name (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  created_at timestamptz DEFAULT now(),
  -- columns
);

CREATE INDEX idx_feature_name_x ON feature_name(x);
```

## RLS
```sql
ALTER TABLE feature_name ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Users can view own" ON feature_name
  FOR SELECT USING (auth.uid() = user_id);
```

## Edge Functions
- `POST /feature` — creates record
- `GET /feature/:id` — retrieves record
- `PATCH /feature/:id` — updates record

## UI
- `FeatureList` component: paginated list with search
- `FeatureForm` component: create/edit form with validation

## QA
- [ ] CRUD operations work
- [ ] RLS prevents unauthorized access
- [ ] Form validation works
- [ ] Loading states shown
- [ ] Error messages displayed
```

### Template: Multi-Agent Prompt

For complex features, structure the prompt for parallel agent execution:

```markdown
# Feature: [Name]

## Agent 1: Schema & Migrations
[Database changes, indexes, RLS]

## Agent 2: API / Backend
[Edge functions, server logic, validation]

## Agent 3: UI / Frontend
[Components, pages, forms, state management]

## Integration Points
- Agent 2 depends on Agent 1's tables
- Agent 3 depends on Agent 2's API responses
- Shared types defined in: [path]

## Verification
After all agents complete:
- [ ] Types match between frontend and backend
- [ ] API responses match UI expectations
- [ ] RLS policies tested with different user roles
```

## Anti-Patterns to Avoid

1. **Scattered instructions** — Don't drip-feed requirements across messages
2. **Vague specs** — "Make it work" is not a spec. Be specific.
3. **No recon** — Always scan existing code before changing it
4. **Skipping QA** — Always include a verification checklist
5. **Over-engineering** — Ship MVP first, iterate later
6. **Sprint ceremonies** — You don't need Jira. You need a spec and execution.

## Context Engineering Tips

- **Front-load context**: Put the most important information first
- **Use XML/markdown structure**: Agents parse structured docs better
- **Include examples**: Show expected inputs/outputs
- **Specify constraints**: "Must use existing auth system" > "handle auth"
- **Define done**: QA checklist = definition of done
- **One spec, one feature**: Don't bundle unrelated work

## When to Use GSD vs. Just Building

**Use GSD (structured spec) when:**
- Feature touches 3+ files or systems
- Multiple database tables involved
- RLS/permissions are critical
- Feature has complex user flows
- You want to delegate to an AI agent cleanly

**Just build when:**
- Quick bug fix
- Single-file change
- Styling/cosmetic update
- You know exactly what to do
