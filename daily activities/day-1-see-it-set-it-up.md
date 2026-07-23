# Day 1: See It, Then Set It Up

## Today's Goal

Watch a short tour of a finished project built with the agentic workflow,
then get every tool installed and verified on your own machine.

By the end of today, you don't need to understand how everything works.
You just need working tools and a picture of where we're headed.

## New Terms Today

You'll hear these five words today. You don't need to memorize them —
they'll come up again every day this week, and full definitions live in
[GLOSSARY.md](GLOSSARY.md).

| Term | What it means (plain language) | When you'll see it |
|---|---|---|
| **Agentic workflow** | A way of building software where you direct an AI agent to write code, and you plan, review, and approve its work | The name for everything we do this week |
| **Agent** | An AI (Claude) that can take a task, make a plan, and write code on its own — with your approval | Day 3, when we build our first component |
| **CLAUDE.md** | A file at the top of your project that tells the agent your rules: tech stack, what "done" means, what it should never do | Day 2, when you write your own |
| **Plan mode** | A setting where the agent proposes its approach *without writing any code yet* — so you can review and approve first | Days 3 and 4, before every build |
| **Deploy** | Putting your app on the internet at a real URL anyone can visit | End of this week — your app, live |

## You Already Know This

Nothing today replaces what you've learned. The agentic workflow is a new
way to *apply* your existing skills:

- **Reading code** — your main job this week is reviewing what the agent
  writes. Everything you know about React, props, and state is what makes
  you able to judge it.
- **Git and GitHub** — same repos, same commits, same branches you've
  been using all along.
- **Your development environment** — VS Code and the terminal work
  exactly the way they always have. We're adding tools, not replacing them.

---

## Part 1: The Tour (Filmer's eShop)

Filmer built a complete e-commerce site using the workflow you're about
to learn. Instead of watching him build it live (that took days!), we'll
make four quick stops. At each stop, we'll answer one question.

**You are not expected to remember the details.** This is a preview of
the week — like a trailer, not the movie.

### Stop 1: What did the plan look like?
We'll look at Filmer's CLAUDE.md and one component spec.
→ *You'll write your own on **Day 2**.*

### Stop 2: What does directing an agent look like?
We'll watch one exchange: a spec goes in, the agent proposes a plan,
Filmer approves it, code comes out.
→ *You'll do this yourself on **Day 3**.*

### Stop 3: What does catching a mistake look like?
We'll see a real moment where the agent got something wrong, and how
Filmer noticed and corrected it.
→ *This is the most important stop. **The agent writes the code, but
you are the reviewer.** That's the whole skill.*

### Stop 4: What did it become?
We'll visit the live site on the internet and click around.
→ *Your own project will be live like this by **Day 5**.*

**Questions are welcome at every stop** — drop them in the channel or
ask out loud. If a question needs a longer answer, we'll note it and
come back to it during setup time or later this week.

**Curious about the project you'll be building?** The full brief is in
the [README](README.md#the-project-an-e-commerce-storefront) — skim it
whenever you like. We'll walk through it properly on Day 2.

---

## Part 2: Setup

Now the main event: getting every tool onto your machine. We'll go
one tool at a time, together. Instructors are floating — stuck for more
than a couple of minutes? Say so or post in the channel. Setup problems
are normal and expected; they are not a sign you did something wrong.

**What each tool is for** (one sentence each):

| Tool | What it's for |
|---|---|
| **Node.js** | Runs JavaScript on your machine; everything else needs it |
| **Claude Desktop** | Where you'll chat with Claude to plan and write your CLAUDE.md |
| **Claude Code** | Where the agent lives — it reads your project and writes code |
| **GitHub account** | Where your repo, branches, and pull requests live (you have this!) |
| **Vercel account** | The service that puts your app on the internet |

### Setup steps

Work through these in order. Check each one off as you go.

1. **Node.js** — install the LTS version from nodejs.org.
   Verify: open a terminal and run `node --version`.
   You should see a version number (v20 or higher).

2. **Claude Desktop** — download and install from claude.ai/download.
   Sign in with your Claude account.
   Verify: you can open it and send a message.

3. **Claude Code** — in your terminal, run the install command
   (instructor will share it in the channel to copy/paste).
   Verify: run `claude --version` and see a version number.

4. **GitHub** — sign in at github.com.
   Verify: you can see your repositories page.

5. **Vercel account** — go to vercel.com and click "Sign Up."
   Choose **"Continue with GitHub"** — this connects the two, which is
   exactly what we want.
   Verify: you can see your (empty) Vercel dashboard.

---

## ✅ Am I Done? (Verification Checklist)

You are finished with Day 1 when every box is checked:

- [ ] `node --version` shows v20 or higher
- [ ] Claude Desktop opens and I can send a message
- [ ] `claude --version` shows a version number
- [ ] I can sign in to GitHub
- [ ] I can sign in to Vercel, and it's connected to my GitHub

**All boxes checked?** You're done — you're ready for Day 2. If there's
time left, you're welcome to explore Claude Desktop or ask questions,
but nothing else is required today.

**A box won't check?** That's fine — tell an instructor before you leave,
or post in the channel. We'll get it sorted before tomorrow. Do not
spend your evening fighting an installer; that's our job to help with.

---

## Tomorrow: Day 2 — Plan Before Code

Tomorrow you'll write the two things every project starts with: your
**CLAUDE.md** (the agent's rulebook) and your **component plan** (what
you'll build, in what order). No code gets written until the plan
exists — that's the number one rule of this workflow, and it's the
skill that matters most.
