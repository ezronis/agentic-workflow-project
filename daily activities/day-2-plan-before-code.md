# Day 2: Plan Before Code

## Today's Goal

Write the two documents every agentic project starts with: your
**CLAUDE.md** (the agent's rulebook) and your **component plan**
(what you'll build, in what order).

By the end of today you'll have a complete plan and zero lines of
application code. That's not behind — that's the workflow working.
Professional agentic development front-loads the thinking so the
building goes right.

## New Terms Today

Full definitions in [GLOSSARY.md](GLOSSARY.md).

| Term | What it means (plain language) | When you'll see it |
|---|---|---|
| **Spec (specification)** | A short written description of one component: what it does, what data it needs, what "working" looks like | You'll write one before every build, starting tomorrow |
| **Definition of done** | The checklist that decides when a task is finished — written *before* the work starts | A section of your CLAUDE.md |
| **Constraint** | A rule you give the agent about what it must use or must not do | The most important sentences in your CLAUDE.md |
| **Scaffold** | The empty starting structure of a project — folders, config, a blank page — before any real features exist | End of today, if we deploy |

## You Already Know This

- **You've read project requirements before.** Today you're doing the
  same thing — reading the [project brief](README.md#the-project-an-e-commerce-storefront)
  — but this time your reader is an agent, and your job is translating
  requirements into instructions it can't misinterpret.
- **You know this stack.** React, Vite, Zustand — the CLAUDE.md you
  write today works *because* you know what these are. Someone who
  never learned the stack couldn't write good constraints for it.
- **You've broken projects into pieces before.** A component plan is
  the same decomposition you've done in every project — which parts
  exist, and what order to build them in.

---

## Part 1: Why Plans Come First

Short demo before you write anything. An instructor will show two
versions of the same request to an agent:

1. **Without a CLAUDE.md**: "build me a product listing page" — and
   what the agent does when it has to guess (watch which state
   library it picks).
2. **With a CLAUDE.md**: the same request, now with rules in place —
   and how the output changes.

The lesson of the whole day in one sentence: **the agent is only as
good as the instructions you wrote before you asked.**

---

## Part 2: Write Your CLAUDE.md

Open Claude Desktop and work *with* Claude to draft your CLAUDE.md.
You're not writing it alone from a blank page, and you're not copying
one — you're having a conversation that produces it. A good opening
prompt:

> I'm starting a React + Vite project (JavaScript) and I need to
> write a CLAUDE.md file for an AI coding agent. Ask me questions
> about my project one at a time, then help me draft it.

Answer Claude's questions using the
[project brief](README.md#the-project-an-e-commerce-storefront).
The tech stack is already decided — your job is getting it into the
document precisely.

Your CLAUDE.md must cover:

- **The stack, named exactly**: React + Vite with JavaScript, Zustand
  for state, Ply CSS for styling, DummyJSON as the only data source.
  ⚠️ If you don't name Zustand, the agent may quietly choose Redux.
  This is why constraints exist.
- **What the agent must never do**: add libraries you didn't approve,
  build more than the one component it was asked for, touch files
  outside its task.
- **Definition of done**: what must be true before any task counts
  as finished (it runs without errors, it matches the spec, you've
  read all of it).
- **Branch conventions**: work happens on branches, never directly
  on main.

There's an annotated example in
[samples/CLAUDE-sample.md](samples/CLAUDE-sample.md) — use it to
check the *shape* of yours, not to copy from. Yours will be worded
differently, and that's correct.

**Drop questions in the channel as you go.** Questions during work
time are the expected behavior, not an interruption. We'll work
through them together in the Q&A at the end.

---

## Part 3: Your Component Plan

With your CLAUDE.md drafted, ask Claude to help you plan the build.
Using the user journey from the brief (Home → Product Listing →
Product Detail → Cart), produce a short ordered list:

1. Which components exist?
2. What order will you build them in, and why?
3. What does each one need from DummyJSON?

Keep it small — a dozen lines is plenty. This is the map you'll
follow starting tomorrow, when you build the first item on it.

---

## Part 4 (Optional): Deploy the Scaffold

If there's time — and only if there's time — we'll create the empty
Vite project, push it to your repo, and connect it to Vercel. A blank
page, live on the internet, at your own URL.

If we don't get here today, it happens later in the week instead.
Nothing is lost either way.

---

## ✅ Am I Done? (Self-Check)

Check your CLAUDE.md against these six questions, privately, at your
own pace. Instructors will read everyone's before Monday and leave
comments — this is support, not grading.

- [ ] Does it name the exact stack — including Zustand and Ply CSS —
      so the agent can't guess?
- [ ] Does it say what the agent must **never** do?
- [ ] Does it define "done"?
- [ ] Does it say that work happens on branches, not main?
- [ ] Does it limit the agent to one component per task?
- [ ] Could a stranger (or an agent) read it and know your rules
      without asking you anything?

And one more:

- [ ] My component plan lists the components in build order

**All checked?** You're done for today — and ready for Monday.

---

## The Weekend (Entirely Optional)

If you're curious, here are safe things to try. None of this is
homework. Nothing you do this weekend can break anything, and
Monday works exactly the same whether you touched this or not.

- Ask Claude to explain any part of your CLAUDE.md back to you
- Ask it: "What questions would you ask me before building the Home
  screen for this project?"
- Browse [dummyjson.com](https://dummyjson.com/) and look at the
  actual product data your store will use
- Think about your store's theme — name, vibe, colors

## Monday: Day 3 — The Component Loop

Monday is the day the agent writes code for the first time. We'll
build the Home screen together as a group: write the spec, review
the agent's plan, approve it, watch it build, and then read every
line it wrote. The plan you finished today is what makes Monday
possible.
