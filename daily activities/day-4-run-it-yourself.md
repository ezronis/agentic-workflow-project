# Day 4: Run It Yourself

## Today's Goal

Run the component loop yourself on the Product Listing. Use the same seven questions as yesterday, then open a pull request and see your work live on the internet at your own URL.

Yesterday you followed along. Today you drive, and instructors are in office-hours mode: nearby, ready when you need them. Needing help is expected. The goal is that you run the loop yourself.

## Functional requirements for today

- Build the Product Listing component on your own using the same loop from yesterday.
- Show a browsable catalog of products from DummyJSON.
- Make the catalog filterable by product category using DummyJSON's built-in categories.
- Render each product card with an image, name, and price.
- Include a loading state and a friendly error state if the fetch fails.
- Make selecting a product lead to its detail page.
- Open a pull request and get the work reviewed and deployed.

## New Terms Today

Full definitions are in [GLOSSARY.md](GLOSSARY.md).

| Term | What it means (plain language) | When you will see it |
|---|---|---|
| **Pull request (PR)** | A request to merge your branch's changes into main after they have been reviewed | Today, when your component is ready |
| **CI (continuous integration)** | An automatic check that runs on your code when you open a PR | Today, the moment your PR opens |
| **Preview deploy** | A temporary live version of your app that Vercel creates for a PR | Today, attached to your PR |

## You Already Know This

- **The whole loop.** You did every step of today's main activity yesterday. Today is more about doing it yourself than learning a new pattern.
- **Pull requests.** You have opened PRs in the curriculum. Today's PR is the same idea. The new part is the robots, CI and preview deploys, that react to it.
- **Fetching and rendering lists.** Product Listing is a fetch, a map over results, and a filter. That is exactly why you can judge the agent's version.

---

## Part 1: The Loop, Round Two

Work through the same loop as yesterday, this time for **Product Listing**. Here is the full checklist. It is the same one, and it will be the same one every time.

```
Write spec → Plan mode: review and approve → Agent builds → Read every line → Review log → Commit
```

### Step 1: Write the spec (`specs/product-listing.md`)

Use the Seven Questions again. There are no hints this time. Your Home spec from yesterday is a good reference for what complete answers look like.

1. **What does this component do, in one sentence?**
2. **Where does it appear in the app?**
3. **What data does it need, and where does that data come from?**
4. **What state does it own, and what props does it receive?**
5. **What can the user do here?**
6. **What does done look like? (2-4 acceptance criteria)**
7. **What should the agent NOT do?**

Before moving on, check that your spec covers what the [brief](README.md#requirements) requires for Product Listing: a browsable catalog, a category filter, cards with image, name, and price, a loading state, and a friendly error state.

*(That last one, the error state, is easy to forget and a good thing to remember.)*

### Step 2: New worktree, new branch

The agent gets a fresh worktree for this component, just like yesterday. The commands are in the channel if you need them.

### Step 3: Plan mode

Send the spec and read the proposed plan. Use the same three checks as yesterday: does it match the spec, does it respect the CLAUDE.md, and is anything unclear? Revise until it is right, then approve it deliberately.

### Step 4: The agent builds

Watch it work. You know what this looks like now.

### Step 5: Read every line

Read every file. The standard is the same: code you cannot explain does not get committed. Instructors are on call for any "what is this line doing?" question. That question never expires.

### Step 6: Review log entry

**Component: Product Listing | Date:**

1. **Something the agent did that I checked:**
2. **Something I questioned, changed, or rejected (and why):**
3. **One thing I learned from reading the code:**

### Step 7: Commit

Commit on the agent's branch, as always.

---

## Part 2: Open Your Pull Request

It is time to send your work toward main. Open a PR from your component branch. Instructors will demo the first one on screen, then you will open yours.

Then watch what happens, because two robots wake up:

- **CI runs.** Automatic checks, lint and build, execute against your PR. Green checks mean the robot found no problems. A red check is not a failure by you. It is the system doing its job before any human had to catch the issue. Read what it says, fix it, push, and it runs again.
- **A preview deploy appears.** Vercel builds your PR and posts a link: a temporary live version of exactly what this PR contains. Click it. That is your app.

When checks are green and the preview looks right, **merge**.

---

## Part 3: Your App, Live

Merging to main triggers the real deploy. Within a couple of minutes, your store, your theme, your Home screen, and your Product Listing are live at your production URL.

Open it. Send the link in the channel. This is the payoff moment, and everyone deserves a reaction for their work.

*(If your scaffold never got deployed on Day 2, today's the day. Flag an instructor and we will do it before the PR step.)*

---

## ✅ Am I Done?

- [ ] `specs/product-listing.md` exists and the Seven Questions are answered
- [ ] I reviewed and approved the agent's plan before it built
- [ ] I read every file the agent created or changed
- [ ] The review log has today's entry
- [ ] My PR went green on CI and I saw the preview deploy
- [ ] I merged it and my live URL shows both components working
- [ ] I posted my link in the channel 🎉

**Not all the way there?** That is fine. Post where you got to in the channel, and tomorrow starts with finishing. That is what Day 5's first block is for.

---

## Tomorrow: Day 5 - Ship, Reflect, Continue

Tomorrow: finishing touches, a short low-pressure demo of what you built, a look back at what you learned, and a look ahead at where this way of working goes next.
