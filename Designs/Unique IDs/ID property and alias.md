---
area: Unique IDs
chooseIf: You also want to open a note by pasting its ID.
optimizes:
  - A reference that survives renames
  - Opening a note by its ID
costs:
  - Needs a tool to create and check
  - IDs clutter name search
upkeep: High
needsTool: Yes
authorsChoice: false
myRating:
---

# ID property and alias

```markdown
---
id: 7c1d5a0e8b2f4f6d9e3a41b6c5d80f27
aliases:
  - 7c1d5a0e8b2f4f6d9e3a41b6c5d80f27
---
```

## Try it

Open the example: [ID property and alias](<../../Examples/Unique IDs/ID property and alias.md>).

- [ ] Open the note by typing the first characters of its ID in `Quick switcher`.
- [ ] Type just `7c` there. What else would show up if a thousand notes had IDs?
- [ ] Duplicate the note. How many notes have this ID now?

## Pros

1. A reference by ID survives a rename or a move.
2. `Quick switcher` finds the note by its ID.

## Cons

1. You need a tool to create IDs, to keep both copies equal and to fix merges.
2. Parts of IDs match when you search for something else.
3. Nobody remembers such an ID, so you can only copy and paste it.
