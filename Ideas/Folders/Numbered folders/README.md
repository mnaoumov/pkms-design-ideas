# Numbered folders

Folders get numeric prefixes, after the [Johnny.Decimal](https://johnnydecimal.com/) system.

The tree has three fixed levels:

1. An **area** is a range of ten numbers, such as `10-19 Reading`.
2. A **category** is one two-digit number inside its area's range, such as `11 Books`.
3. An **item** is the category number, a dot and a two-digit number, such as `11.02 Harry Potter`. Only item folders hold notes.

Each level holds at most ten entries, except items, of which a category can hold up to a hundred. The number is the item's short ID: `11.02` names one item wherever you write it, in a link, a task or a chat.

An [index note](<./Index.md>) lists every ID that has been given out. To add an item, pick its category, take the next unused number from the index, write the index entry, and only then create the folder. A retired ID is never given to another item.

Example:

- [10-19 Reading/11 Books/11.01 J.K. Rowling](<./10-19 Reading/11 Books/11.01 J.K. Rowling/J.K. Rowling.md>).
- [10-19 Reading/11 Books/11.02 Harry Potter](<./10-19 Reading/11 Books/11.02 Harry Potter/Harry Potter.md>).
- [10-19 Reading/11 Books/11.03 Harry Potter and the Philosopher's Stone](<./10-19 Reading/11 Books/11.03 Harry Potter and the Philosopher's Stone/Harry Potter and the Philosopher's Stone.md>).
- [10-19 Reading/12 Articles/12.01 As We May Think](<./10-19 Reading/12 Articles/12.01 As We May Think/As We May Think.md>).

## Pros

- Fixed sort order: the tree sorts the same way in every file manager and app.
- Short IDs: an item can be named by its number alone.
- Shallow tree: three levels keep paths short.
- The ten-entry limit forces you to decide what the categories are, instead of growing the tree without bound.
- The index shows the whole system in one note.

## Cons

- Upfront design: areas and categories must be chosen before notes are filed, and changing them later renumbers folders.
- Hard limits: an area that needs an eleventh category has to be split or merged with another.
- No deeper hierarchy: a series inside an author inside books has to be flattened into sibling items, as `11.02` and `11.03` above show.
- Numbers carry no meaning by themselves, so you look them up in the index.
- The index has to be kept in sync with the folders by hand or by a tool.
- Cannot put one note in multiple hierarchies.
