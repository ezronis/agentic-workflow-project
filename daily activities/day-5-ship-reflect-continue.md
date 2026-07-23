# Day 5: Ship, Reflect, Continue

## Today's Goal

Finish and polish what you built, share it, reflect on what you
learned, and see where this way of working goes at larger scale.

There is nothing new to install today and no new loop to learn.
Today is about landing the week.

## New Terms Today

The last two — and today you only need to recognize them, not use
them. Full definitions in [GLOSSARY.md](GLOSSARY.md).

| Term | What it means (plain language) | When you'll see it |
|---|---|---|
| **Orchestrator** | An agent that coordinates other agents — breaking a big job into tasks and delegating them | Today, as a preview of the workflow at scale |
| **Sub-agent** | An agent that receives one delegated task and works on it in its own worktree | Alongside "orchestrator" — you already know the worktree half! |

## You Already Know This

Today's whole premise: **you now know the workflow.** Five days ago,
every term in the glossary was new. Today you've written a CLAUDE.md,
spec'd two components, approved two agent plans, read every line of
two builds, and shipped to a live URL. Everything in today's preview
of "bigger" is the loop you already ran — just more of it, in
parallel.

---

## Part 1: Finish and Polish

First block is open work time, instructors floating:

- **Not merged yet?** That's the priority — finish Day 4's loop and
  get your URL live. This is normal and planned-for; it's why today
  starts this way.
- **Already live?** Polish time. Styling passes with Ply CSS, your
  store's theme, an empty-state message, a nicer loading state —
  your call. Small improvements only: if it needs the agent, it
  needs a spec, even today. (Especially today.)

---

## Part 2: Show What You Built

Everyone shares what they made. **Two formats — pick whichever suits
you, both count equally:**

- **Live walkthrough** (2–3 minutes): click through your deployed
  app and point out one thing you're glad you built.
- **Review log walkthrough** (2–3 minutes): share your screen on
  your review log and talk through one entry — something you
  questioned, changed, or verified, and what you learned.

No slides, no preparation required, no grading. Questions from the
group are welcome; "I don't know yet" is a complete answer.

---

## Part 3: Reflection

Write a short reflection — a few sentences per prompt, in
`reflection.md` in your repo. Written, private, at your own pace;
share as much or as little in the retro as you want.

1. **What did you build?** (Plain description — imagine telling
   someone outside the program.)
2. **How did the AI help?** Where was it genuinely faster or better
   than working by hand?
3. **What was confusing or frustrating?** Be specific — this is the
   most useful section for us, and for you.
4. **How did this compare to projects you've built by hand?** What
   felt the same? What felt completely different?
5. **Look at your review log.** What's one moment where *you* being
   the reviewer mattered?

---

## Part 4: Retro (Group Conversation)

An open conversation about the week — what worked, what didn't,
what we'd change. Prompts we'll use, so nothing is a surprise:

- One thing that clicked this week
- One thing that's still fuzzy (fuzzy is fine — naming it is the win)
- One thing you'd tell someone starting this training next cohort

---

## Part 5: Where This Workflow Goes Next

A short preview — watching, not doing — of what this exact workflow
looks like on bigger projects:

- **Multiple agents at once.** An **orchestrator** agent breaks a
  large job into single-component tasks and delegates each to a
  **sub-agent** — each in its own worktree, on its own branch, with
  its own PR. Sound familiar? It's your loop, run in parallel. The
  spec discipline you practiced is exactly what makes delegation
  possible: agents can only work in parallel because each task is
  specified precisely enough to stand alone.
- **The review log grows up.** On bigger projects the log becomes a
  running professional document. The fuller format is in
  [samples/ai-review-log-template.md](samples/ai-review-log-template.md)
  — same three questions at its core, same skill, bigger canvas.
- **Your app can keep growing.** Product Detail and Cart are the
  natural next specs, and the loop works exactly the same for them.
  Your repo, your pace, entirely optional — see
  [Beyond this week](README.md#requirements) in the brief.

---

## ✅ Am I Done? (Glossary Self-Check)

Last checklist of the week — and it's the glossary, turned into a
mirror. For each term, could you explain it to someone in your own
words? Check the ones you can. (Private, for you. Unchecked boxes
are your "ask about this" list, not failures.)

- [ ] Agentic workflow
- [ ] Agent
- [ ] CLAUDE.md
- [ ] Plan mode
- [ ] Spec
- [ ] Constraint
- [ ] Definition of done
- [ ] Worktree
- [ ] The component loop
- [ ] AI review log
- [ ] Pull request
- [ ] CI
- [ ] Preview deploy
- [ ] Deploy
- [ ] Orchestrator / sub-agent (recognize is enough!)

Five days ago, this list was a foreign language. Look at it now.

---

## After This Week

- Your repo, your app, and your live URL are yours to keep and grow.
- The channel stays open — questions welcome any time.
- The loop is yours now: **spec → plan → approve → build → read →
  log.** Every project you build with an agent, for the rest of your
  career, runs on some version of it. This week is where you
  learned it.
