# Glossary

Every new term from the week, in one place. Each day's file introduces
only the terms you need that day - this is the full collection, for
looking things up whenever you want.

You are not expected to memorize these. Pattern recognition comes from
seeing the words used in context, day after day. That's by design.

| Term | What it means (plain language) | When you'll see it |
|---|---|---|
| **Agentic workflow** | A way of building software where you direct an AI agent to write code, and you plan, review, and approve its work | The name for everything we do this week (Day 1) |
| **Agent** | An AI (Claude) that can take a task, make a plan, and write code on its own - with your approval | Day 3, when we build our first component |
| **CLAUDE.md** | A file at the top of your project that tells the agent your rules: tech stack, what "done" means, what it should never do | Day 2, when you write your own |
| **Plan mode** | A setting in Claude Code where the agent proposes its approach *without writing any code yet* - so you can review and approve first | Days 3 and 4, before every build |
| **Deploy** | Putting your app on the internet at a real URL anyone can visit | End of the week - your app, live |
| **Spec (specification)** | A short written description of one component: what it does, what data it needs, what "working" looks like | Days 3 and 4 - you write one before every build |
| **Definition of done** | The checklist that decides when a task is finished - written *before* the work starts | A section of your CLAUDE.md (Day 2) |
| **Constraint** | A rule you give the agent about what it must use or must not do (e.g., "use Zustand, never Redux") | The most important sentences in your CLAUDE.md (Day 2) |
| **Scaffold** | The empty starting structure of a project - folders, config, a blank page - before any real features exist | Day 2 or later, when your project gets created |
| **Worktree** | A separate working copy of your repo where an agent can work on its own branch without touching anything else | Day 3, when the agent gets its own workspace |
| **The component loop** | The repeating cycle this whole workflow runs on: spec → plan mode → approve → build → read every line → log → commit | Day 3 (together) and Day 4 (yourself) |
| **AI review log** | Your running record of what the agent produced and what you questioned, corrected, or rejected | Days 3 and 4, after every build |
| **Pull request (PR)** | A request to merge your branch's changes into main, where they can be reviewed first | Day 4, when your component is ready |
| **CI (continuous integration)** | An automatic robot that checks your code (lint, build) every time you open a PR - before a human ever reviews it | Day 4, when you open your first PR |
| **Preview deploy** | A temporary live version of your app that Vercel creates for each PR, so you can see changes on the internet before merging | Day 4 |
| **MCP (Model Context Protocol)** | A way to connect Claude directly to other tools and services (like Vercel or your codebase) so it can see and use them | Mentioned during setup; you'll use it more in larger projects |
| **Orchestrator** | An agent that coordinates other agents - breaking a big job into tasks and delegating them | Day 5, named as where this workflow goes at scale |
| **Sub-agent** | An agent that receives one delegated task from an orchestrator and works on it in its own worktree | Day 5, alongside "orchestrator" |

## A note on how to use this

When a term shows up during the week and doesn't stick - that's
normal. Look it up here, or just ask in the channel. Asking what a
word means is exactly the kind of question this training exists for.
