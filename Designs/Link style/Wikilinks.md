---
area: Link style
chooseIf: You stay in apps that know wikilinks, and type links by hand.
optimizes:
  - Quick to type
  - Easy to read in raw text
costs:
  - Not standard Markdown
  - A short link can be ambiguous
standardMarkdown: No
readableWithSpaces: Yes
survivesMoveWithoutApp: Yes, for a link by name
authorsChoice: false
myRating:
---

# Wikilinks

```markdown
[[Note]]
[[Note|Text to show]]
[[./relative/path/to/note]]
[[/path/from/the/vault/root]]
```

## Try it

Open the example: [Wikilinks](<../../Examples/Link style/Wikilinks.md>).

- [ ] Follow both links. The vault has several notes with that name: which one did the short link open?
- [ ] Open the same file on GitHub. Can you still follow them?
- [ ] Move the `Notes` folder beside the example with your file manager, not in Obsidian. Which links still work?

## Pros

1. Quick to type.
2. The raw text stays readable.
3. A link by name still works after the file moves, as long as the name is unique.

## Cons

1. Not part of the Markdown standard: GitHub shows one in a repository file as plain text.
2. A link by name is ambiguous when two notes share the name.
3. A path from the vault root breaks when you open another folder as the vault.
