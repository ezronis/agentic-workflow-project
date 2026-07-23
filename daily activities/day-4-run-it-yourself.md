# Day 4: Run It Yourself

## Today's Goal

Run the component loop yourself on the Product Listing - same seven
questions, same steps as yesterday - then open a pull request and see
your work live on the internet at your own URL.

Yesterday we drove together. Today you drive, and instructors are in
office-hours mode: working nearby, ready when you call. Needing help
is expected - the goal is that *you* run the loop, not that you run
it alone in silence.

## New Terms Today

Full definitions in [GLOSSARY.md](GLOSSARY.md).

| Term | What it means (plain language) | When you'll see it |
|---|---|---|
| **Pull request (PR)** | A request to merge your branch's changes into main, where they can be reviewed first | Today, when your component is ready |
| **CI (continuous integration)** | An automatic robot that checks your code every time you open a PR - before any human looks at it | Today, the moment your PR opens |
| **Preview deploy** | A temporary live version of your app that Vercel creates for each PR, so you can see changes online before merging | Today, attached to your PR |

## You Already Know This

- **The whole loop.** You did every step of today's main activity
  yesterday. Today is recognition, not new learning - the checklist
  below is *identical* to Day 3's flow.
- **Pull requests.** You've opened PRs in the curriculum. Today's PR
  is the same thing - the only new part is the robots (CI and
  preview deploys) that now react to it.
- **Fetching and rendering lists.** Product Listing is a fetch, a
  map over results, and a filter - patterns you've written by hand.
  That's exactly why you can judge the agent's version.

---

## Part 1: The Loop, Round Two

Work through the same loop as yesterday, this time for the
**Product Listing**. Here's the full checklist - it's the same one,
and it will be the same one every time, forever:

```
Write spec → Plan mode: review & approve → Agent builds → 
Read every line → Review log → Commit
```

### Step 1: Write the spec (`specs/product-listing.md`)

The Seven Questions again - no hints this time. Your Home spec from
yesterday is a good reference for what complete answers look like.

1. **What does this component do, in one sentence?**
2. **Where does it appear in the app?**
3. **What data does it need, and where does that data come from?**
4. **What state does it own, and what props does it receive?**
5. **What can the user do here?**
6. **What does "done" look like? (2–4 acceptance criteria)**
7. **What should the agent NOT do?**

Before moving on, check your spec covers what the
[brief](README.md#requirements) requires for Product Listing:
browsable catalog, category filter, cards with image/name/price,
loading state, and a friendly error state.

*(That last one - the error state - is easy to forget and a great
thing to be the person who remembered.)*

### Step 2: New worktree, new branch

The agent gets a fresh worktree for this component, just like
yesterday. Yesterday's commands are in the channel if you need them.

### Step 3: Plan mode

Send the spec, read the proposed plan. Same three checks as
yesterday: matches the spec? respects the CLAUDE.md? anything
unclear? Revise until it's right, then approve - deliberately.

### Step 4: The agent builds

Watch it work. You know what this looks like now.

### Step 5: Read every line

Every file, same standard: code you can't explain doesn't get
committed. Instructors are on call for any "what is this line
doing?" - that question never expires.

### Step 6: Review log entry

**Component: Product Listing | Date:**

1. **Something the agent did that I checked:**
2. **Something I questioned, changed, or rejected (and why):**
3. **One thing I learned from reading the code:**

### Step 7: Commit

On the agent's branch, as always.

---

## Part 2: Open Your Pull Request

Time to send your work toward main. Open a PR from your component
branch - instructors will demo the first one on screen, then you
open yours.

Then watch what happens, because two robots wake up:

- **CI runs.** Automatic checks (lint, build) execute against your
  PR. Green checks mean the robot found no problems. A red check
  isn't a failure by you - it's the system doing its job *before*
  any human had to catch the issue. Read what it says; fix; push;
  it runs again.
- **A preview deploy appears.** Vercel builds your PR and posts a
  link - a temporary, live, on-the-internet version of exactly what
  this PR contains. Click it. That's your app.

When checks are green and the preview looks right: **merge.**

---

## Part 3: Your App, Live

Merging to main triggers the real deploy. Within a couple of
minutes, your store - your theme, your Home screen, your Product
Listing - is live at your production URL.

Open it. Send the link in the channel. This is the payoff moment,
and everyone's link deserves a reaction.

*(If your scaffold never got deployed on Day 2, today's the day -
flag an instructor and we'll do it before the PR step.)*

---

## ✅ Am I Done?

- [ ] `specs/product-listing.md` exists - Seven Questions answered
- [ ] I reviewed and approved the agent's plan before it built
- [ ] I read every file the agent created or changed
- [ ] Review log has today's entry
- [ ] My PR went green on CI and I saw the preview deploy
- [ ] Merged - and my live URL shows both components working
- [ ] I posted my link in the channel 🎉

**Not all the way there?** Completely fine. Post where you got to in
the channel, and tomorrow starts with finishing - that's literally
what Day 5's first block is for.

---

## Tomorrow: Day 5 - Ship, Reflect, Continue

Tomorrow: finishing touches, a short low-pressure demo of what you
built (with options for how), a look back at what you learned, and a
look ahead at where this way of working goes next.
