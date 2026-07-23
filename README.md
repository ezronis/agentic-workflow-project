# Agentic Workflow Training

Learn to build software by planning, directing, and reviewing an AI agent, using the React and development habits you already know.

This is a five-day training and the capstone for the Agentic Workflow module. You will build the first two screens of a real e-commerce app while working with instructors through each step. The app matters, but the main thing you are learning is how to work with an AI coding partner.

**New here?** Start with [Day 1](daily%20activities/day-1-see-it-set-it-up.md). Each day's file has the notes for that day. Questions are welcome in the Discord channel anytime.

---

## The Project: An E-Commerce Storefront

You will build your own online store. The store is small on purpose. The main skill is directing an AI agent like a developer: plan before coding, give it one task at a time, and read what it writes.

Each student builds their own version in their own repo and deploys it to their own live URL. You will work on your own project, but you will not be alone. Instructors will be there throughout the week.

### The user journey (MVP)

Home → Product Listing → Product Detail → Cart

A shopper lands on the home page, browses products, views details, and adds items to a cart.

**This week you will build Home and Product Listing.** The same loop works for the rest of the app too.

### Make it yours

The product data comes from DummyJSON categories like smartphones, fragrances, furniture, sunglasses, and more. Your store's name, look, and personality are up to you. Pick a theme and carry it through your styling.

### Requirements

**Home screen**
- Entry point of the app
- Displays featured products from DummyJSON
- Includes navigation to the product listing
- Links featured products to their detail pages

**Product Listing**
- Shows a browsable catalog pulled from DummyJSON
- Lets users filter by category
- Shows product image, name, and price on each card
- Has a loading state and a friendly error state if the fetch fails

**Beyond this week** (optional, if you want to keep building):
Product Detail, Cart with Firestore persistence, and stretch ideas like search, checkout, and accounts. Your repo is yours. The loop you learn this week works the same way for all of them.

### Tech stack

| Layer | Choice | Notes |
|---|---|---|
| Front end | React + Vite (JavaScript) | The stack from the curriculum |
| State management | Zustand | Use this in your CLAUDE.md so the agent does not default to Redux |
| Styling | [Ply CSS](https://www.plycss.com/) | Component and style library |
| Data source | [DummyJSON](https://dummyjson.com/) | Mock product inventory, no custom database |
| Database | Firestore | Used if you continue into cart persistence |
| Auth | Firebase Auth | Only if you reach that section |
| Deployment | Vercel | Deploys from your GitHub repo |

### How you will work

These are the habits this training is meant to teach:

1. **Plan before code.** No code is generated until there is a written plan. Your CLAUDE.md and component plan come first.
2. **One component at a time.** The agent gets one clear task, not a whole app.
3. **Read everything the agent writes.** If you cannot explain the code, it should not ship.
4. **Use Git for everything.** Branches, commits, and PRs are part of the workflow, with an agent contributing.

---

## The Five Days

| Day | File | Goal |
|---|---|---|
| 1 | [See It, Then Set It Up](daily%20activities/day-1-see-it-set-it-up.md) | Watch a finished project tour and install and verify every tool |
| 2 | [Plan Before Code](daily%20activities/day-2-plan-before-code.md) | Write your CLAUDE.md and component plan before any code |
| 3 | [The Component Loop](daily%20activities/day-3-the-component-loop.md) | Build the Home screen together: spec, plan, build, review |
| 4 | [Run It Yourself](daily%20activities/day-4-run-it-yourself.md) | Do the same loop on Product Listing and deploy it |
| 5 | [Ship, Reflect, Continue](daily%20activities/day-5-ship-reflect-continue.md) | Polish, demo, reflect, and look ahead |

### How each day works

Each day's file follows the same shape, so you always know what to expect:

1. **Today's goal** - one sentence
2. **New terms** - the new words for the day, defined there
3. **You already know this** - how today connects to skills you already have
4. **The activities** - demo first, then hands-on, in order
5. **Am I done?** - a checklist so you know where you stand

No timers, no racing. Done is defined by the checklist, not the clock.

### What you will have by Day 5

- Your own deployed app at a live URL, with Home and Product Listing working
- Your own CLAUDE.md, written by you
- Two passes through the component loop
- A short reflection on what you built, how the AI helped, and what felt confusing

The main thing you will leave with is a way of working. Plan before code, handle one task at a time, and review what the agent writes.

---

## Where Things Live

- [GLOSSARY.md](GLOSSARY.md) - every new term from the week, in plain language, with when you will see it
- [samples/](samples/) - an annotated example CLAUDE.md and a review log template for larger projects
- **Discord channel** - questions anytime, session previews before each day, and daily goals

## For Instructors

Session preview posts for Discord are in [setup/session-previews.md](setup/session-previews.md). The Day 1 demo follows the 4-stop format described in [Day 1](daily%20activities/day-1-see-it-set-it-up.md). The Day 2 demo, comparing a project with and without a CLAUDE.md, should be pre-staged as two saved conversations, not run live.
