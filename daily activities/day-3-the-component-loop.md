# Day 3: The Component Loop

## Today's Goal

Run the full component loop, together, one time: write a spec for the
Home screen, review the agent's plan, approve it, let it build, and
then read every line it wrote.

This loop is the heart of the entire workflow. Everything else this
week — the tools, the CLAUDE.md, the plan — exists to make this loop
work. Today we do it as a group. Tomorrow you do it yourself.

## New Terms Today

Full definitions in [GLOSSARY.md](GLOSSARY.md).

| Term | What it means (plain language) | When you'll see it |
|---|---|---|
| **The component loop** | The repeating cycle: spec → plan mode → approve → build → read every line → log | Today, and every build after |
| **Worktree** | A separate working copy of your repo where the agent works on its own branch, without touching anything else | Today, when the agent gets its workspace |
| **AI review log** | Your running record of what the agent produced and what you questioned, corrected, or rejected | Today, after the build |

## You Already Know This

- **Props and state.** The spec you write today asks "what state does
  this component own, and what props does it receive?" You can answer
  that because you've spent months learning the difference. Someone
  who skipped that learning couldn't write this spec — or judge
  whether the agent respected it.
- **Branches.** A worktree is a new word for a familiar idea: work
  happens off to the side, on a branch, and joins main only when it's
  ready. Same git you know, one new trick.
- **Reading React.** When the agent finishes, you'll read a component
  file. It will look like the components you've written by hand —
  because it is one. You just didn't type it.

---

## The Loop (today's map)

```
Write spec → Plan mode: review & approve → Agent builds → 
Read every line → Review log → Commit
```

We'll walk through it top to bottom, together, building the Home
screen. Every step happens on screen, and every student runs it on
their own machine at the same time. Say something the moment you're
not seeing what's on screen — catching that early is easy, catching
it late is hard.

---

## Part 1: Set Up the Agent's Workspace

Before the agent writes anything, it needs a place to work that isn't
your main branch. We'll create a worktree together — the agent's own
copy of the project, on its own branch.

Why this matters (the one-sentence version): if the agent works in
its own worktree, it *cannot* accidentally touch your main branch, no
matter what it does. You'll see the instructor's terminal for the
exact commands, and they'll be posted in the channel to copy.

---

## Part 2: Write the Spec — Together

Before the agent builds the Home screen, we answer these questions as
a group. Your answers *are* the spec. Write yours in a file called
`specs/home.md` in your repo — we'll fill it in together, question by
question.

**The Seven Questions** (with hints for the Home screen):

1. **What does this component do, in one sentence?**
   *Hint: A shopper's first view — featured products and a way into
   the catalog.*

2. **Where does it appear in the app?**
   *Hint: It's the entry point — the first thing anyone sees.*

3. **What data does it need, and where does that data come from?**
   *Hint: Featured products. DummyJSON has an endpoint for products —
   which one, and how many do you want to feature?*

4. **What state does it own, and what props does it receive?**
   *Hint: Think about the fetched products, and whether anything here
   needs to be shared with other components later.*

5. **What can the user do here?**
   *Hint: The brief says featured products link toward detail pages,
   and there's navigation to the listing.*

6. **What does "done" look like? (2–4 acceptance criteria)**
   *Hint: Write them as sentences you could check: "Featured products
   appear on load." "Clicking ___ goes to ___."*

7. **What should the agent NOT do?**
   *Hint: No other components. No routing beyond what this screen
   needs. No new libraries.*

These same seven questions come back tomorrow for Product Listing —
and they're the questions you'll ask before every component you ever
spec. The questions are the skill.

---

## Part 3: Plan Mode — Review Before Code

Now the spec goes to the agent — but in **plan mode**, which means
the agent proposes its approach and *waits*. No code yet.

Together, we read the agent's proposed plan and ask:

- Does it match the spec — all of it, and nothing beyond it?
- Did it respect the CLAUDE.md? (Check: did it say Zustand?)
- Is there anything in the plan you don't understand? **Ask now** —
  in the room or in the channel. An unclear plan is the cheapest
  possible place to catch a problem.

If the plan is wrong or unclear, we revise it and look again. Only
when it's right do we approve. **Approving the plan is a real
decision you're making — not a formality.**

---

## Part 4: The Agent Builds

Approve, and watch. The agent writes the Home screen in its worktree.

While it works, notice what it's doing — which files it creates,
what order it works in. You don't need to catch everything. You're
building familiarity, not taking a test.

---

## Part 5: Read Every Line

The build is done. Now the most important part of the entire loop:
**open every file the agent created or changed, and read it.**

We'll do the first read-through together on screen, then you read
your own. As you read, ask about anything — "what is this line
doing?" is the single best question in this entire training, and
there's no limit on how many times you can ask it.

The standard we hold all week: **code you can't explain doesn't get
committed.** Not because of a rule — because you're the reviewer,
and unexplained code is unreviewed code.

### Your review log (answer right here, in `review-log.md` in your repo)

**Component: Home | Date:**

1. **Something the agent did that I checked:**

2. **Something I questioned, changed, or rejected (and why):**

3. **One thing I learned from reading the code:**

Three sentences is a complete entry. If the agent did everything
right and you changed nothing, write what you *verified* — checking
and finding it correct is real review work.

---

## Part 6: Commit

The Home screen is reviewed and understood. Commit it on the agent's
branch. Tomorrow it becomes part of your first pull request.

---

## ✅ Am I Done?

- [ ] `specs/home.md` exists with my answers to the Seven Questions
- [ ] I saw the agent's plan and approved it (or revised it first)
- [ ] The Home screen builds and runs on my machine
- [ ] I read every file the agent created or changed
- [ ] My review log has today's entry — all three prompts answered
- [ ] The work is committed on the agent's branch

**Something unclear or unfinished?** Post in the channel — tonight or
tomorrow morning both work. Tomorrow starts from wherever you
actually are, not from where the checklist says.

---

## Tomorrow: Day 4 — Run It Yourself

Tomorrow you run this same loop on the Product Listing — same seven
questions, same steps — but you're driving, and instructors are on
call instead of leading. Then the part you've been waiting for: your
work goes up in a pull request and out to a live URL.
