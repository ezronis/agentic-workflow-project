# AI Review Log

> **What this is:** The fuller version of the review log you kept
> during training - same three questions at its core, expanded for
> larger projects with many components. During the training week,
> the short inline version in Day 3 and Day 4 is all you need. This
> template is for when your projects grow.

One entry per component. The log is a running professional document:
it proves review happened, it's where your learning accumulates, and
over time it becomes a record of how your judgment developed.

---

## Entry Template

```markdown
## Component: ____________  |  Branch: ____________  |  Date: ______

### What the agent produced
(One or two sentences: what was built, from which spec.)

### What I checked
(What did you verify? Against the spec? Against the CLAUDE.md?
Against your own knowledge of how this should work?)

### What I questioned, corrected, or rejected - and why
(The heart of the entry. "Nothing" is rarely the honest answer;
if everything was right, what did you verify to *know* it was right?)

### What I learned
(A pattern you noticed, a method you looked up, a question you asked
- anything that's now yours.)

### Follow-ups
(Anything to revisit later: a shortcut taken, a piece you want to
understand more deeply, a refactor for another day.)
```

---

## Example Entry

```markdown
## Component: Product Listing  |  Branch: agent/product-listing  |  Date: -

### What the agent produced
ProductListing component with category filter, from
specs/product-listing.md.

### What I checked
Fetch call against the DummyJSON docs; that filter state lives in
Zustand per the CLAUDE.md; all four acceptance criteria by hand.

### What I questioned, corrected, or rejected - and why
The first plan had no error state - the spec required a friendly
message on fetch failure. Caught it in plan mode, revised before any
code was written.

### What I learned
Plan mode is the cheapest place to catch a missing requirement -
fixing the plan took one sentence; fixing built code would have
taken a rework loop.

### Follow-ups
The loading spinner is unstyled - add it to the Ply CSS polish pass.
```
