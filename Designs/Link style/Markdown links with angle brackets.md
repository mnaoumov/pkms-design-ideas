---
area: Link style
chooseIf: You want links that work in any Markdown tool, and your names have spaces.
optimizes:
  - Works in any Markdown tool
  - Readable paths
costs:
  - Verbose
standardMarkdown: Yes
readableWithSpaces: Yes
survivesMoveWithoutApp: No
authorsChoice: true
myRating:
---

# Markdown links with angle brackets

```markdown
[Text to show](<./Note.md>)
[Text to show](<../path/to/Note with spaces.md>)
```

Every link in this vault is written this way, except those in the examples of the other styles.

## Try it

Open the example: [Markdown links with angle brackets](<../../Examples/Link style/Markdown links with angle brackets.md>).

- [ ] Follow the link here, then on GitHub.
- [ ] Switch to Source mode and compare it with [Markdown links](<./Markdown links.md>).
- [ ] Move the `Notes` folder beside the example with your file manager, not in Obsidian. Does the link still work?

## Pros

1. Standard Markdown, so it works in most tools.
2. A relative path says exactly which note it means.
3. A path with spaces stays readable.

## Cons

1. Verbose.
2. In Obsidian, a path that does not start with `./` or `../` can [open a different note than you expect](https://forum.obsidian.md/t/add-settings-to-control-link-resolution-mode/69560).
