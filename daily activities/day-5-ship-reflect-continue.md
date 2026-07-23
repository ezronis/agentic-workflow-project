# Day 5: Ship, Reflect, Continue

## Today's Goal

Finish and polish what you built, share it, reflect on what you learned, and see where this way of working goes at larger scale.

There is nothing new to install today and no new loop to learn. Today is about landing the week.

## Functional requirements for today

- Finish any work that still needs to be merged or polished.
- Make sure the app is live and that the Home and Product Listing work from the training week is working as expected.
- Share what you built, reflect on what you learned, and note what was confusing or useful.
- Leave the week with a clear next step for where the app could grow, including Product Detail and Cart as the natural next pieces.

## New Terms Today

The last two are here, and today you only need to recognize them, not use them. Full definitions are in [GLOSSARY.md](GLOSSARY.md).

| Term | What it means (plain language) | When you will see it |
|---|---|---|
| **Orchestrator** | An agent that coordinates other agents by breaking a big job into smaller tasks | Today, as a preview of the workflow at scale |
| **Sub-agent** | An agent that receives one delegated task and works on its own worktree | Alongside orchestrator, since you already know the worktree half |

## You Already Know This

Today is based on one simple idea: **you now know the workflow.** Five days ago, every term in the glossary was new. Today you have written a CLAUDE.md, spec'd two components, approved two agent plans, read every line of two builds, and shipped to a live URL. Everything in today's preview of bigger work is the loop you already ran, just more of it in parallel.

---

## Part 1: Finish and Polish

The first block is open work time, with instructors floating:

- **Not merged yet?** That is the priority. Finish Day 4's loop and get your URL live. This is normal and planned for. That is why today starts this way.
- **Already live?** Use the time to polish. Styling passes with Ply CSS, your store's theme, an empty-state message, a nicer loading state. Small improvements only. If it needs the agent, it still needs a spec, even today.

---

## Part 2: Show What You Built

Everyone shares what they made. **Two formats: pick whichever suits you, and both count.**

- **Live walkthrough** (2-3 minutes): click through your deployed app and point out one thing you are glad you built.
- **Review log walkthrough** (2-3 minutes): share your screen on your review log and talk through one entry: something you questioned, changed, or verified, and what you learned.

No slides, no prep required, no grading. Questions from the group are welcome. "I do not know yet" is a complete answer.

---

## Part 3: Reflection

Write a short reflection in `reflection.md` in your repo. A few sentences per prompt is enough. Write it privately at your own pace, and share as much or as little in the retro as you want.

1. **What did you build?** Write a plain description, as if you were telling someone outside the program.
2. **How did the AI help?** Where was it genuinely faster or better than working by hand?
3. **What was confusing or frustrating?** Be specific. This is one of the most useful sections for us and for you.
4. **How did this compare to projects you have built by hand?** What felt the same, and what felt completely different?
5. **Look at your review log.** What is one moment where your role as reviewer mattered?

---

## Part 4: Retro (Group Conversation)

This is an open conversation about the week: what worked, what did not, and what we would change. These are the prompts we will use, so nothing is a surprise:

- One thing that clicked this week
- One thing that is still fuzzy (fuzzy is fine; naming it is the win)
- One thing you would tell someone starting this training next cohort

---

## Part 5: Where This Workflow Goes Next

Here is a short preview of what this workflow looks like on bigger projects:

- **Multiple agents at once.** An **orchestrator** agent breaks a large job into single-component tasks and delegates each to a **sub-agent**. Each one works in its own worktree, on its own branch, with its own PR. This should feel familiar. It is your loop, run in parallel. The spec discipline you practiced is what makes delegation possible: agents can only work in parallel when each task is specific enough to stand alone.
- **The review log grows up.** On bigger projects, the log becomes a running professional document. The fuller format is in [samples/ai-review-log-template.md](samples/ai-review-log-template.md). It uses the same three questions at its core and the same skill, just on a bigger canvas.
- **Your app can keep growing.** Product Detail and Cart are the natural next specs, and the loop works the same for them. Your repo, your pace, entirely optional. See [Beyond this week](README.md#requirements) in the brief.

---

## ✅ Am I Done? (Glossary Self-Check)

This last checklist is really a glossary self-check. For each term, could you explain it to someone in your own words? Check the ones you can. These are private. Unchecked boxes are your "ask about this" list, not failures.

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
- [ ] Orchestrator / sub-agent (recognize is enough)

Five days ago, this list was a foreign language. Look at it now.

---

## After This Week

- Your repo, your app, and your live URL are yours to keep and grow.
- The channel stays open. Questions are welcome any time.
- The loop is yours now: **spec → plan → approve → build → read → log.** Every project you build with an agent for the rest of your career will run on some version of it. This week is where you learned it.
