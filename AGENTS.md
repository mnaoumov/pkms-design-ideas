# AGENTS.md

## Filing an issue (for AI agents and humans)

Open issues through the [issue forms](https://github.com/mnaoumov/pkms-design-ideas/issues/new/choose), not as blank issues.

Filing from the CLI or the API (`gh issue create --body`, or an AI agent filing for you) skips the form, and `gh issue create --template` cannot load an issue form. In that case, open the matching form in [`.github/ISSUE_TEMPLATE/`](https://github.com/mnaoumov/pkms-design-ideas/tree/HEAD/.github/ISSUE_TEMPLATE), copy every field as a `### <label>` heading in the form's order, and fill in each one. Always state the version you used and your operating system.

## How the vault is built

1. `Areas/` has one note per question, listing its designs and embedding its view of `Catalogue.base`.
2. `Designs/<area>/` has one note per design. Its properties feed `Catalogue.base`, so copy them all from another design in the same area. Leave `myRating` empty: it belongs to the reader.
3. `Examples/<design>/` holds the notes a reader tries the design on. Every folder and index example has the same six subjects: an author, a series, a book, an essay, the essay's author and a task.
4. To add a design, write its note and its example, then add it to its area's list. A new area also needs a view in `Catalogue.base` and an entry in `Start here.md` and `README.md`.
5. Links are relative Markdown links with angle brackets, so they work on GitHub. The examples of other link styles are the only exception.
6. The vault uses no community plugin.
