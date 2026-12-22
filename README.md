# Design Skill

An agent skill for designing software with AI without losing the plot.

When an AI writes a whole design in one go, it's hard to follow. You end up with a long document, a plan, a task list and a dependency graph, and no real grasp of any of them. This skill fixes that. The design gets built one section at a time. Each section is short, mostly bullets and pictures, and you approve it before the next one exists.

It works for new systems (greenfield) and for changes to existing ones (brownfield).

## How it works

The skill walks through these sections in order:

1. **Problem statement.** Your words, restated. Solution-free: no technologies or architecture. Implementation ideas go to a "Parked for later" list so nothing is lost.
2. **Current state.** Brownfield only. A picture of the existing system, drawn from the actual code.
3. **Scope.** Goals, non-goals and constraints.
4. **Open questions and risks.** Unknowns, each with how it gets resolved.
5. **Use cases.** As small diagrams, numbered so tasks can trace back to them.
6. **Very high-level design.** Broad components and how they connect. No internals.
7. **Detailed design.** Only for the components being built next.
8. **Tasks.** Big tasks, not micro tasks. Each one has a prior state, an end state and a check. Straightforward work, like well-known integrations, is bucketed into one task.
9. **Task dependency graph.** Small, because the tasks are big.

### The rules that keep it readable

- One section per turn. Nothing is drafted ahead.
- Every section is gated. It moves on only after you approve.
- Phrases and points, with a one-line "why" for every decision.
- Pictures (Mermaid) for use cases and designs.
- Every section fits on one screen.
- No low-level design until a component is about to be built.
- If you change an earlier section, later sections are marked stale and revisited.

## Install

### Claude Code

```bash
claude plugin marketplace add uditk2/design-skill
claude plugin install design-skill@uditk2-design-skill
```

Or from inside a session:

```text
/plugin install design-skill --marketplace uditk2/design-skill
```

Then start a design with:

```text
/design-skill:design
```

Or just ask Claude to design something. The skill triggers on its own when you're designing or scoping a project.

### Claude app (claude.ai and desktop)

Download this repository as a ZIP and upload it under Plugins › Add › Upload plugin.

### Other agents

The skill is a single Markdown file at [`skills/design/SKILL.md`](skills/design/SKILL.md). Any agent that supports the open skill format can use it, or you can paste it in as instructions.

## Feedback

Issues and pull requests are welcome. If a section produced something hard to follow, open an issue with the example. That's the most useful feedback for this skill.

## License

MIT
