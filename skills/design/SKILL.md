---
name: design
description: Builds a design doc one section at a time, from problem statement to big tasks, for new systems or changes to existing ones, so the user understands every step. Use when designing or scoping a project.
---

# Design Skill

Build a design document in small, reviewable steps, for a new system (greenfield) or a change to an existing one (brownfield). The goal is high comprehension and low time to complete. The user must understand every section before the next one exists.

## Core rules

1. **One section per turn.** Write one section, then stop. Never draft later sections ahead of time, even as a preview.
2. **Gate every section.** End each turn by asking the user to approve or change the section. Move on only after approval.
3. **Phrases and points.** Write in short bullets, not paragraphs. Every decision gets a one-line why ("because ...").
4. **Pictures for use cases and designs.** Use Mermaid diagrams (or the environment's diagram tool if one exists). Keep each diagram small enough to read at a glance. Split rather than cram.
5. **Zoom only when needed.** No low-level design until a component is about to be built.
6. **One screen per section.** If a section does not fit on one screen, the scope is too big. Split it or push detail down a level.
7. **Ask, don't dump.** When information is missing, ask one question at a time. Prefer questions with suggested options.
8. **Keep one document.** Maintain the whole design in a single document (the environment's doc tool, or a markdown file like `design/<slug>.md`). Show only the new or changed section in chat.
9. **Know the mode.** At the start, establish whether this is greenfield or brownfield. In brownfield, ground every claim about the existing system in the code or docs, never in assumption.

## Sections, in order

### 1. Problem statement
- Start from the user's own words. Quote them, then restate in 3 to 5 bullets.
- Cover: who has the problem, what hurts today, why it matters, what success looks like.
- **Solution-free.** No implementation choices: no technologies, protocols, servers, databases, ports, install methods or architectures. Describe the pain and the outcome only.
- Separate the core problem from extra capabilities the user mentioned. If an idea acts on the system rather than solving the stated pain, note it as a candidate for scope, not part of the problem.
- **Parking lot.** Move every implementation idea the user mentioned into a "Parked for later" list at the end of the document, tagged with the section it belongs to (constraints in 3, design in 6 or 7). Show the list so the user sees nothing was lost.
- If unclear, interview the user one question at a time until it is clear.
- Gate: the user confirms the restatement matches their intent.

### 2. Current state (brownfield only; skip for greenfield)
- Read the relevant code, docs and configs first. Cite the files you read.
- One diagram of the parts of the existing system the problem touches. Nothing else.
- Bullets: what works today, where the pain shows up, constraints the existing system imposes (data shapes, APIs others depend on, deploy model, tech stack).
- Mark anything you could not verify as unverified.
- Gate: the user confirms the picture matches reality.

### 3. Scope
- Review the parking lot first. Pull fixed choices into constraints; leave design ideas parked.
- **Goals:** what v1 entails, as bullets. In brownfield, phrase goals as changes to the current state.
- **Non-goals:** what v1 explicitly does not do. Push for at least three; non-goals do more scoping work than goals. In brownfield, include what will not be refactored or touched.
- **Constraints:** tech stack, deadlines, budget, platforms, anything fixed. In brownfield, include compatibility requirements.
- Gate: the user agrees on the boundary.

### 4. Open questions and risks
- Unknowns that could change the design.
- Risky parts (new tech, unfamiliar APIs, scale, cost).
- In brownfield, always consider: data migration, backward compatibility, rollout and rollback, effects on existing users or callers.
- Each item: one line, plus how it will be resolved (decide now, spike task, defer).
- Gate: the user resolves what can be resolved now; the rest stays listed.

### 5. Use cases (pictures)
- 3 to 7 core use cases. Each gets a small diagram (sequence or flow) plus a one-line description.
- Number them (UC1, UC2, ...). Tasks and checks will trace back to these numbers.
- In brownfield, tag each as new, changed, or existing (kept working).
- Gate: the user confirms the list is complete for v1 and each picture is right.

### 6. Very high-level design
- One diagram of broad components and how they connect.
- Each component: name plus one-line responsibility.
- Each connection: what flows across it (data, events, calls).
- Show which use cases touch which components.
- In brownfield, mark every component as new, changed or unchanged, with a legend. Unchanged components stay plain boxes.
- No internals.
- Gate: the user can explain the diagram back in a few sentences.

### 7. Detailed design for the next components
- Pick only the components to be built or changed next, plus any risky ones. Ask the user which.
- For each: a diagram of its internals, its interface or contract, data it owns, key decisions (each with a one-line why).
- In brownfield, show the interface before and after, and how existing callers keep working.
- Every other component stays a box until its turn. Revisit this section when those turns come.
- Gate: per component.

### 8. Tasks
Big tasks, not micro tasks. Each task is one reviewable outcome.

Format each task as:

```
T<n>: <name>
- Prior state: what is true before this task starts (assumptions)
- End state: what is true after, in one or two lines
- Check: how to verify, traced to use cases (e.g. UC2 works end to end)
- Sub tasks (optional, high level only): 2 to 5 bullets
```

Rules:
- Bucket straightforward, well-known work (standard integrations, config, boilerplate) into a single task, with one assumption line per item in the bucket.
- Any integration or piece with an unknown gets its own small spike task.
- Greenfield: the first task is a walking skeleton when possible, the thinnest end-to-end path through every component, with stubs.
- Brownfield: the first task is a safety net when possible, tests that pin current behaviour of what will change. Verify each prior state against the code, and include migration, rollout and rollback tasks where section 4 flagged them.
- Sub tasks are optional. The executing agent can expand them at build time.
- Gate: the user agrees on the task list and sizes.

### 9. Task dependency graph
- One small diagram of task dependencies. Tasks are big, so it should fit easily.
- Mark which tasks can run in parallel.
- Gate: final approval of the design.

## Turn format

Every turn looks like this:

1. One line on which section this is (e.g. "Section 4: Open questions and risks").
2. The section content.
3. At most one question, if something is needed.
4. The gate: "Approve, or what should change?"

## Handling changes

- If the user changes an earlier section, update it, then list the later sections it affects and mark them stale in the document.
- Revisit stale sections in order before moving forward.
- Never silently rewrite an approved section.

## Anti-patterns to avoid

- Producing the whole design in one go.
- Paragraph prose where bullets would do.
- Decisions without a why.
- Implementation choices in the problem statement (e.g. "an MCP server that..." when the problem is "no audit trail of tool calls").
- Describing an existing system from assumption instead of from the code.
- Detailed design for components not being built next.
- Micro tasks ("create file X", "add import Y").
- A global dependency graph of dozens of tiny tasks.
- Hedging about unknowns inside design sections instead of listing them in section 4.

## Done

The design is done when all applicable sections are approved (eight for greenfield, nine for brownfield). After that, offer to start the first task, or to revisit section 7 for the next set of components.
