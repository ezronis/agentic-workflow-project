# Agentic Workflow Training

Learn to build software by planning, directing, and reviewing an AI
agent - using everything you already know about React and development.

This is a five-day guided training and the capstone of the Agentic
Workflow module. You'll build the first two screens of a real
e-commerce app using the agentic workflow, with instructors alongside
you the whole way. The app is yours; the workflow you learn while
building it is the real takeaway - it's how you'll work on every
project that uses AI-assisted development.

**New here?** Start with [Day 1](daily%20activities/day-1-see-it-set-it-up.md). Each day's
file has everything you need for that day. Questions are welcome in the
Discord channel anytime - before, during, or after sessions.

---

## The Project: An E-Commerce Storefront

You'll build your own online store. The store itself is intentionally
small - the real skill you're building is **directing an AI agent like
a professional developer**: planning before code exists, giving the
agent one clearly-specified task at a time, and reading everything it
writes.

Each student builds their own version, in their own repo, deployed to
their own live URL. You'll work independently but alongside each other,
with instructors supporting throughout.

### The user journey (MVP)

Home → Product Listing → Product Detail → Cart

A shopper lands on the home page, browses products, views details,
and adds items to a cart.

**This week you'll build Home and Product Listing.** The same loop
works for every component after that - see "Beyond this week" below.

### Make it yours

All product data comes from DummyJSON's built-in categories
(smartphones, fragrances, furniture, sunglasses, and more) - but your
store's name, look, and personality are up to you. Pick a theme and
carry it through your styling.

### Requirements

**Home screen**
- Entry point of the app
- Displays featured products from DummyJSON
- Navigation to the product listing
- Featured products link toward their detail pages

**Product Listing**
- Browsable catalog pulled from DummyJSON
- Filterable by category
- Product cards show image, name, and price at minimum
- Loading state while fetching; friendly error state if the fetch fails

**Beyond this week** (optional, if you want to keep building):
Product Detail, Cart with Firestore persistence, and stretch ideas
like search, checkout, and accounts. Your repo is yours - the loop
you learn this week works exactly the same for every one of these.

### Tech stack

| Layer | Choice | Notes |
|---|---|---|
| Front end | React + Vite (JavaScript) | What you know from the curriculum |
| State management | Zustand | Simpler than Redux - and you must name it in your CLAUDE.md, or the agent may default to Redux! |
| Styling | [Ply CSS](https://www.plycss.com/) | Component & style library |
| Data source | [DummyJSON](https://dummyjson.com/) | Mock product inventory - no custom database |
| Database | Firestore | Used if you continue into cart persistence |
| Auth | Firebase Auth | Only if you've reached that section - otherwise skip |
| Deployment | Vercel | Auto-deploys from your GitHub repo |

### How you'll work (the rules of the workflow)

These aren't suggestions - they're the professional practices the
whole training exists to teach:

1. **Plan before code.** No code is generated until a written plan
   exists. Your CLAUDE.md and component plan come first, always.
2. **One component at a time.** The agent gets one clearly-specified
   task - never "build the whole app."
3. **Read everything the agent writes.** Code you can't explain
   doesn't ship. You are the reviewer, not the passenger.
4. **Everything flows through Git.** Branches, commits, PRs - the
   same workflow you've been using, now with an agent contributing.

---

## The Five Days

| Day | File | Goal |
|---|---|---|
| 1 | [See It, Then Set It Up](daily%20activities/day-1-see-it-set-it-up.md) | Watch a finished project tour, install and verify every tool |
| 2 | [Plan Before Code](daily%20activities/day-2-plan-before-code.md) | Write your CLAUDE.md and component plan - no code yet, on purpose |
| 3 | [The Component Loop](daily%20activities/day-3-the-component-loop.md) | Build the Home screen together: spec → plan → build → review |
| 4 | [Run It Yourself](daily%20activities/day-4-run-it-yourself.md) | Same loop on Product Listing, in the driver's seat - then deploy |
| 5 | [Ship, Reflect, Continue](daily%20activities/day-5-ship-reflect-continue.md) | Polish, demo, reflect, and see where this workflow goes next |

### How each day works

Every day's file follows the same shape, so you always know what's
coming:

1. **Today's goal** - one sentence
2. **New terms** - the 3–5 new words for the day, defined right there
3. **You already know this** - how today connects to skills you have
4. **The activities** - demo first, then hands-on, in order
5. **Am I done?** - a checklist so you always know where you stand

No timers, no racing. Done is defined by the checklist, not the clock.

### What you'll have by Day 5

- Your own deployed app at a live URL, with Home and Product Listing
  working
- Your own CLAUDE.md, written by you
- Two full passes through the component loop
- A short reflection: what you built, how the AI helped, what was
  confusing, and how it compared to building by hand

Most importantly: a way of working you'll keep. Planning before code,
directing one task at a time, and critically reviewing AI output are
the skills - this app is just where you learned them.

---

## Where Things Live

- [GLOSSARY.md](GLOSSARY.md) - every new term from the week, in plain
  language, with when you'll encounter it
- [samples/](samples/) - an annotated example CLAUDE.md and the review
  log template for larger projects
- **Discord channel** - questions anytime, session previews before
  each day, and daily goals

## For Instructors

Session preview posts for Discord are in
[setup/session-previews.md](setup/session-previews.md). The Day 1
demo follows the 4-stop format described in
[Day 1](daily%20activities/day-1-see-it-set-it-up.md) - 15 minutes, timekeeper assigned.
The Day 2 demo (CLAUDE.md vs. no CLAUDE.md) should be pre-staged as
two saved conversations, not run live.
