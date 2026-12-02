---
area: Link style
chooseIf: You want links that work in any Markdown tool, and your names have no spaces.
optimizes:
  - Works in any Markdown tool
costs:
  - Verbose
  - Spaces turn into %20
standardMarkdown: Yes
readableWithSpaces: No
survivesMoveWithoutApp: No
authorsChoice: false
myRating:
---

# Markdown links

```markdown
[Text to show](./Note.md)
[Text to show](../path/to/Note%20with%20spaces.md)
```

## Try it

Open the example: [Markdown links](<../../Examples/Link style/Markdown links.md>).

- [ ] Follow the link here, then on GitHub.
- [ ] Switch to Source mode and read the path aloud.
- [ ] Move the `Notes` folder beside the example with your file manager, not in Obsidian. Does the link still work?

## Pros

1. Standard Markdown, so it works in most tools.
2. A relative path says exactly which note it means.

## Cons

1. Verbose.
2. A path with spaces is hard to read.
3. In Obsidian, a path that does not start with `./` or `../` can [open a different note than you expect](https://forum.obsidian.md/t/add-settings-to-control-link-resolution-mode/69560).
