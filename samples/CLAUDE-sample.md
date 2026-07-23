# Sample CLAUDE.md (Annotated)

> **How to use this file:** This is a *reference for the shape* of a
> good CLAUDE.md - not a file to copy. Yours will be worded
> differently, and that's correct. The `> Why this section exists`
> notes are annotations for you; they wouldn't appear in a real
> CLAUDE.md.

---

```markdown
# CLAUDE.md - [Your Store Name]

## Project

A small e-commerce storefront. Shoppers browse featured products,
view a listing filterable by category, and (eventually) view product
details and manage a cart. Product data comes from DummyJSON only.
```

> **Why this section exists:** The agent reads this first. Two or
> three sentences of context prevent a hundred wrong guesses.

```markdown
## Tech Stack - exact, no substitutions

- React + Vite, JavaScript (NOT TypeScript)
- State management: Zustand (NEVER Redux, never Context-as-store)
- Styling: Ply CSS (https://www.plycss.com/) - no other UI libraries
- Data: DummyJSON API (https://dummyjson.com/) - the only data source
- Deployment: Vercel via GitHub integration
```

> **Why this section exists:** Anything you don't specify, the agent
> chooses for you. "State management: Zustand" is the difference
> between your stack and the agent's favorite stack. The NEVERs are
> load-bearing.

```markdown
## Rules - what you must never do

- Never install a library I haven't approved in the task
- Never build more than the one component the task asks for
- Never modify files outside the current task's scope
- Never commit directly to main - all work happens on branches
```

> **Why this section exists:** Constraints are the most important
> sentences in the file. Each rule here prevents a specific real
> failure mode (surprise dependencies, boil-the-ocean builds,
> collateral changes, polluted main).

```markdown
## Workflow

- One component per task, always
- Plan mode first: propose an approach and wait for my approval
  before writing any code
- Each task works in its own git worktree, on its own branch
```

> **Why this section exists:** This encodes the component loop so
> the agent follows it even when you forget to say so in a prompt.

```markdown
## Definition of Done

A task is complete only when:
- The app runs locally with no errors or console warnings
- The component matches every acceptance criterion in its spec
- No files outside the task's scope were changed
- The code is simple enough that I can explain every line
```

> **Why this section exists:** "Done" defined *before* work starts is
> what makes review objective instead of vibes. The last line is the
> review standard for the whole workflow, written into the rulebook.

---

## The test your own CLAUDE.md should pass

Could a stranger - or an agent - read it and know your rules without
asking you a single question? If yes, it's doing its job.
