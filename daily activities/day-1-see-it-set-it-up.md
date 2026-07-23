# Day 1: See It, Then Set It Up

## Today's Goal

Watch a short tour of a finished project built with the agentic workflow, then get every tool installed and verified on your own machine.

By the end of today, you do not need to understand everything. You just need working tools and a sense of where the week is headed.

## Functional requirements for today

- Install and verify the required tools on your machine.
- Make sure Node.js, Claude Desktop, Claude Code, GitHub, and Vercel are all ready to use.
- Leave the day with a working setup so you can start the workflow on Day 2.

## New Terms Today

You will hear these five words today. You do not need to memorize them. They will come up again this week, and the full definitions are in [GLOSSARY.md](GLOSSARY.md).

| Term | What it means (plain language) | When you will see it |
|---|---|---|
| **Agentic workflow** | A way of building software where you direct an AI agent to write code, and you plan, review, and approve its work | The name for everything we do this week |
| **Agent** | An AI (Claude) that can take a task, make a plan, and write code on its own, with your approval | Day 3, when we build our first component |
| **CLAUDE.md** | A file at the top of your project that tells the agent your rules: tech stack, what done means, and what it should never do | Day 2, when you write your own |
| **Plan mode** | A setting where the agent proposes its approach without writing any code yet, so you can review and approve it first | Days 3 and 4, before every build |
| **Deploy** | Putting your app on the internet at a real URL anyone can visit | End of this week, when your app goes live |

## You Already Know This

Nothing here replaces what you already know. The agentic workflow is a new way to use your existing skills:

- **Reading code** - your main job this week is reviewing what the agent writes. Everything you know about React, props, and state is what makes you able to judge it.
- **Git and GitHub** - same repos, same commits, same branches you have been using all along.
- **Your development environment** - VS Code and the terminal work the same way they always have. We are adding tools, not replacing them.

---

## Part 1: The Tour (Filmer's eShop)

Filmer built a complete e-commerce site using the workflow you are about to learn. Instead of watching him build it live, we will make four quick stops. Each stop answers one question.

**You are not expected to remember the details.** This is a preview of the week, like a trailer.

### Stop 1: What did the plan look like?
We will look at Filmer's CLAUDE.md and one component spec.
→ *You will write your own on **Day 2**.*

### Stop 2: What does directing an agent look like?
We will watch one exchange: a spec goes in, the agent proposes a plan, Filmer approves it, and code comes out.
→ *You will do this yourself on **Day 3**.*

### Stop 3: What does catching a mistake look like?
We will see a real moment where the agent got something wrong, and how Filmer noticed it and fixed it.
→ *This is the most important stop. **The agent writes the code, but you are the reviewer.** That is the main skill.*

### Stop 4: What did it become?
We will visit the live site on the internet and click around.
→ *Your own project will be live like this by **Day 5**.*

**Questions are welcome at every stop.** Ask them in the channel or out loud. If a question needs a longer answer, we will note it and come back to it during setup time or later in the week.

**Curious about the project you will build?** The full brief is in the [README](README.md#the-project-an-e-commerce-storefront). Read it whenever you like. We will walk through it properly on Day 2.

---

## Part 2: Setup

Now the main event: getting every tool onto your machine. We will go one tool at a time. Instructors will be around. If you get stuck for more than a couple of minutes, say so or post in the channel. Setup problems are normal.

**What each tool is for** (one sentence each):

| Tool | What it is for |
|---|---|
| **Node.js** | Runs JavaScript on your machine; everything else needs it |
| **Claude Desktop** | Where you will chat with Claude to plan and write your CLAUDE.md |
| **Claude Code** | Where the agent lives; it reads your project and writes code |
| **GitHub account** | Where your repo, branches, and pull requests live |
| **Vercel account** | The service that puts your app on the internet |

### Setup steps

Work through these in order. Check each one off as you go.

1. **Node.js** - install the LTS version from nodejs.org.
   Verify: open a terminal and run `node --version`.
   You should see a version number (v20 or higher).

2. **Claude Desktop** - download and install from claude.ai/download.
   Sign in with your Claude account.
   Verify: you can open it and send a message.

3. **Claude Code** - in your terminal, run the install command (your instructor will share it in the channel to copy and paste).
   Verify: run `claude --version` and see a version number.

4. **GitHub** - sign in at github.com.
   Verify: you can see your repositories page.

5. **Vercel account** - go to vercel.com and click "Sign Up."
   Choose **"Continue with GitHub"** - this connects the two, which is what we want.
   Verify: you can see your empty Vercel dashboard.

---

## ✅ Am I Done? (Verification Checklist)

You are finished with Day 1 when every box is checked:

- [ ] `node --version` shows v20 or higher
- [ ] Claude Desktop opens and I can send a message
- [ ] `claude --version` shows a version number
- [ ] I can sign in to GitHub
- [ ] I can sign in to Vercel and it is connected to my GitHub

**All boxes checked?** You are done and ready for Day 2. If you still have time, feel free to explore Claude Desktop or ask questions. Nothing else is required today.

**A box will not check?** That is fine. Tell an instructor before you leave or post in the channel. We will get it sorted before tomorrow.

---

## Tomorrow: Day 2 - Plan Before Code

Tomorrow you will write the two things every project starts with: your **CLAUDE.md** and your **component plan**. No code gets written until the plan exists. That is the main rule of this workflow.
