# Day 2: Plan Before Code

## Today's Goal

Write the two documents every agentic project starts with: your **CLAUDE.md** and your **component plan**.

By the end of today, you should have a clear plan and zero lines of application code. That is not a setback. It is the point of the workflow.

## Functional requirements for today

- Write a CLAUDE.md that names the stack, the rules, and what done means.
- Define the constraints the agent must follow while building the app.
- Create a simple component plan for the app flow from Home to Product Listing to Product Detail to Cart.
- Prepare the project so tomorrow's build work can start from a clear plan.
- Make sure the plan is based on the product requirements, including the Home and Product Listing scope for the training week.

## New Terms Today

Full definitions are in [GLOSSARY.md](GLOSSARY.md).

| Term | What it means (plain language) | When you will see it |
|---|---|---|
| **Spec (specification)** | A short written description of one component: what it does, what data it needs, and what working looks like | You will write one before every build, starting tomorrow |
| **Definition of done** | The checklist that decides when a task is finished, written before the work starts | A section of your CLAUDE.md |
| **Constraint** | A rule you give the agent about what it must use or must not do | One of the most important parts of your CLAUDE.md |
| **Scaffold** | The empty starting structure of a project: folders, config, a blank page, before real features exist | End of today, if we deploy |

## You Already Know This

- **You have read project requirements before.** Today you are doing the same thing, reading the [project brief](README.md#the-project-an-e-commerce-storefront), but this time your reader is an agent and your job is turning requirements into instructions it cannot misread.
- **You know this stack.** React, Vite, Zustand. The CLAUDE.md you write today works because you know what these things are. Someone who has never learned the stack would not write good constraints for it.
- **You have broken projects into pieces before.** A component plan is the same kind of decomposition: which parts exist, and in what order to build them.

---

## Part 1: Why Plans Come First

Before you write anything, an instructor will show two versions of the same request to an agent:

1. **Without a CLAUDE.md**: "build me a product listing page" and what the agent does when it has to guess (watch which state library it picks).
2. **With a CLAUDE.md**: the same request, now with rules in place, and how the output changes.

The lesson for the day is simple: **the agent is only as good as the instructions you wrote before you asked it for help.**

---

## Part 2: Write Your CLAUDE.md

Open Claude Desktop and work with Claude to draft your CLAUDE.md. You are not writing it alone from a blank page, and you are not copying one. You are having a conversation that produces it. A good opening prompt is:

> I'm starting a React + Vite project (JavaScript) and I need to write a CLAUDE.md file for an AI coding agent. Ask me questions about my project one at a time, then help me draft it.

Answer Claude's questions using the [project brief](README.md#the-project-an-e-commerce-storefront). The tech stack is already decided. Your job is to put it into the document clearly.

Your CLAUDE.md should cover:

- **The stack, named exactly**: React + Vite with JavaScript, Zustand for state, Ply CSS for styling, and DummyJSON as the only data source. If you do not name Zustand, the agent may quietly choose Redux. That is why constraints matter.
- **What the agent must never do**: add libraries you did not approve, build more than the one component it was asked for, or touch files outside its task.
- **Definition of done**: what must be true before any task counts as finished. It should run without errors, match the spec, and be code you can explain.
- **Branch conventions**: work happens on branches, never directly on main.

There is an annotated example in [samples/CLAUDE-sample.md](samples/CLAUDE-sample.md). Use it to check the shape of your file, not to copy it. Your version should sound different, and that is fine.

**Drop questions in the channel as you go.** Questions during work time are expected, not a distraction. We will work through them together in the Q&A at the end.

---

## Part 3: Your Component Plan

With your CLAUDE.md drafted, ask Claude to help you plan the build. Using the user journey from the brief (Home → Product Listing → Product Detail → Cart), produce a short ordered list:

1. Which components exist?
2. What order will you build them in, and why?
3. What does each one need from DummyJSON?

Keep it short. A dozen lines is plenty. This is the map you will follow starting tomorrow, when you build the first item on it.

---

## Part 4 (Optional): Deploy the Scaffold

If there is time, and only if there is time, we will create the empty Vite project, push it to your repo, and connect it to Vercel. A blank page, live on the internet, at your own URL.

If we do not get here today, it happens later in the week instead. Nothing is lost either way.

---

## ✅ Am I Done? (Self-Check)

Check your CLAUDE.md against these six questions, on your own time. Instructors will read everyone's before Monday and leave comments. This is support, not grading.

- [ ] Does it name the exact stack, including Zustand and Ply CSS, so the agent cannot guess?
- [ ] Does it say what the agent must **never** do?
- [ ] Does it define done?
- [ ] Does it say that work happens on branches, not main?
- [ ] Does it limit the agent to one component per task?
- [ ] Could a stranger, or an agent, read it and know your rules without asking you anything?

And one more:

- [ ] My component plan lists the components in build order

**All checked?** You are done for today and ready for Monday.

---

## The Weekend (Entirely Optional)

If you are curious, here are some safe things to try. None of this is homework. Nothing you do this weekend can break anything, and Monday works the same whether you touched this or not.

- Ask Claude to explain any part of your CLAUDE.md back to you
- Ask it: "What questions would you ask me before building the Home screen for this project?"
- Browse [dummyjson.com](https://dummyjson.com/) and look at the actual product data your store will use
- Think about your store's theme: name, vibe, colors

## Monday: Day 3 - The Component Loop

Monday is the day the agent writes code for the first time. We will build the Home screen together as a group: write the spec, review the agent's plan, approve it, watch it build, and then read every line it wrote. The plan you finished today is what makes Monday possible.
