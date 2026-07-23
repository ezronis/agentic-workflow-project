# Day 3: The Component Loop

## Today's Goal

Run the full component loop once, together: write a spec for the Home screen, review the agent's plan, approve it, let it build, and then read every line it wrote.

This loop is the center of the workflow. Everything else this week, the tools, the CLAUDE.md, and the plan, exists to make this loop work. Today we do it as a group. Tomorrow you will do it yourself.

## Functional requirements for today

- Build the Home screen as a single component using the agreed spec.
- Make the home page the entry point for the app.
- Show featured products from DummyJSON and include navigation to the product listing.
- Make featured products link to their detail pages.
- Follow the loop of spec, plan, approval, build, and review without skipping steps.

## New Terms Today

Full definitions are in [GLOSSARY.md](GLOSSARY.md).

| Term | What it means (plain language) | When you will see it |
|---|---|---|
| **The component loop** | The repeating cycle: spec → plan mode → approve → build → read every line → log | Today, and every build after |
| **Worktree** | A separate working copy of your repo where the agent works on its own branch without touching anything else | Today, when the agent gets its workspace |
| **AI review log** | Your record of what the agent produced and what you questioned, corrected, or rejected | Today, after the build |

## You Already Know This

- **Props and state.** The spec you write today asks what state this component owns and what props it receives. You can answer that because you have spent months learning the difference. Someone who skipped that learning could not write this spec, or judge whether the agent respected it.
- **Branches.** A worktree is a new word for a familiar idea: work happens off to the side, on a branch, and joins main only when it is ready. Same git you know, one new trick.
- **Reading React.** When the agent finishes, you will read a component file. It will look like the components you have written by hand, because it is one. You just did not type it.

---

## The Loop (Today's Map)

```
Write spec → Plan mode: review and approve → Agent builds → Read every line → Review log → Commit
```

We will walk through it top to bottom, together, building the Home screen. Every step happens on screen, and each student runs it on their own machine at the same time. Say something as soon as you are not sure what is on screen. It is easier to catch that early than late.

---

## Part 1: Set Up the Agent's Workspace

Before the agent writes anything, it needs a place to work that is not your main branch. We will create a worktree together: the agent's own copy of the project, on its own branch.

Why this matters in one sentence: if the agent works in its own worktree, it cannot accidentally touch your main branch. You will see the instructor's terminal for the exact commands, and they will be posted in the channel to copy.

---

## Part 2: Write the Spec - Together

Before the agent builds the Home screen, we answer these questions as a group. Your answers are the spec. Write them in a file called `specs/home.md` in your repo. We will fill it in together, question by question.

**The Seven Questions** (with hints for the Home screen):

1. **What does this component do, in one sentence?**
   *Hint: A shopper's first view: featured products and a way into the catalog.*

2. **Where does it appear in the app?**
   *Hint: It is the entry point: the first thing anyone sees.*

3. **What data does it need, and where does that data come from?**
   *Hint: Featured products. DummyJSON has an endpoint for products. Which one, and how many do you want to feature?*

4. **What state does it own, and what props does it receive?**
   *Hint: Think about the fetched products, and whether anything here needs to be shared with other components later.*

5. **What can the user do here?**
   *Hint: The brief says featured products link toward detail pages, and there is navigation to the listing.*

6. **What does done look like? (2-4 acceptance criteria)**
   *Hint: Write them as sentences you could check: "Featured products appear on load." "Clicking ___ goes to ___."*

7. **What should the agent NOT do?**
   *Hint: No other components. No routing beyond what this screen needs. No new libraries.*

These same seven questions come back tomorrow for Product Listing, and they are the questions you will ask before every component you spec. The questions are the skill.

---

## Part 3: Plan Mode - Review Before Code

Now the spec goes to the agent, but in **plan mode**, which means the agent proposes its approach and waits. No code yet.

Together, we read the agent's proposed plan and ask:

- Does it match the spec, all of it and nothing beyond it?
- Did it respect the CLAUDE.md? Check whether it said Zustand.
- Is there anything in the plan you do not understand? Ask now, in the room or in the channel. An unclear plan is the cheapest place to catch a problem.

If the plan is wrong or unclear, we revise it and look again. Only when it is right do we approve. **Approving the plan is a real decision you are making, not a formality.**

---

## Part 4: The Agent Builds

Approve, and watch. The agent writes the Home screen in its worktree.

While it works, notice what it is doing: which files it creates, and what order it works in. You do not need to catch everything. You are building familiarity, not taking a test.

---

## Part 5: Read Every Line

The build is done. Now the most important part of the loop: **open every file the agent created or changed, and read it.**

We will do the first read-through together on screen, then you will read your own. As you read, ask about anything. "What is this line doing?" is one of the best questions in this training, and there is no limit on how many times you can ask it.

The standard we hold all week is simple: **code you cannot explain does not get committed.** You are the reviewer, and unexplained code is unreviewed code.

### Your review log (answer right here, in `review-log.md` in your repo)

**Component: Home | Date:**

1. **Something the agent did that I checked:**

2. **Something I questioned, changed, or rejected (and why):**

3. **One thing I learned from reading the code:**

Three sentences is a complete entry. If the agent did everything right and you changed nothing, write what you verified. Checking and finding it correct is real review work.

---

## Part 6: Commit

The Home screen is reviewed and understood. Commit it on the agent's branch. Tomorrow it becomes part of your first pull request.

---

## ✅ Am I Done?

- [ ] `specs/home.md` exists with my answers to the Seven Questions
- [ ] I saw the agent's plan and approved it, or revised it first
- [ ] The Home screen builds and runs on my machine
- [ ] I read every file the agent created or changed
- [ ] My review log has today's entry and all three prompts are answered
- [ ] The work is committed on the agent's branch

**Something unclear or unfinished?** Post in the channel tonight or tomorrow morning. Tomorrow starts from wherever you actually are, not from where the checklist says.

---

## Tomorrow: Day 4 - Run It Yourself

Tomorrow you run this same loop on the Product Listing. Same seven questions, same steps, but you are driving, and instructors are on call instead of leading. Then the part you have been waiting for: your work goes into a pull request and out to a live URL.
