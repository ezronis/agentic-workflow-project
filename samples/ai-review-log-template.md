# AI Review Log

> **What this is:** The fuller version of the review log you kept during training. It uses the same three questions at its core, but it is expanded for larger projects with many components. During the training week, the short inline version in Day 3 and Day 4 is all you need. This template is for when your projects grow.

Keep one entry per component. The log is a running professional document. It shows that review happened, it stores what you learned, and over time it becomes a record of how your judgment developed.

---

## Entry Template

```markdown
## Component: ____________  |  Branch: ____________  |  Date: ______

### What the agent produced
(One or two sentences: what was built, and from which spec.)

### What I checked
(What did you verify? Against the spec? Against the CLAUDE.md?
Against your own knowledge of how this should work?)

### What I questioned, corrected, or rejected - and why
(The heart of the entry. "Nothing" is rarely the honest answer. If everything was right, what did you verify to know it was right?)

### What I learned
(A pattern you noticed, a method you looked up, or a question you asked. Anything that is now yours.)

### Follow-ups
(Anything to revisit later: a shortcut taken, a piece you want to understand more deeply, or a refactor for another day.)
```

---

## Example Entry

```markdown
## Component: Product Listing  |  Branch: agent/product-listing  |  Date: -

### What the agent produced
ProductListing component with category filter, from specs/product-listing.md.

### What I checked
Fetch call against the DummyJSON docs; that filter state lives in
Zustand per the CLAUDE.md; all four acceptance criteria by hand.

### What I questioned, corrected, or rejected - and why
The first plan had no error state. The spec required a friendly message on fetch failure, so I caught it in plan mode and revised it before any code was written.

### What I learned
Plan mode is the cheapest place to catch a missing requirement. Fixing the plan took one sentence; fixing built code would have meant a rework loop.

### Follow-ups
The loading spinner is unstyled - add it to the Ply CSS polish pass.
```
