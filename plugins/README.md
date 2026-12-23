# Corvus plugins

A plugin adds something to Corvus without waiting for a new release. These plugins need
**Corvus 0.5.2 or later**; Math preview's list needs **0.5.3**, and its Options **0.5.4**: Corvus offers the update
itself, or download it from the [latest release](https://github.com/Subirac/corvus-releases/releases/latest).

| Plugin | Version | What it does |
| --- | --- | --- |
| [Tree lists](tree-1.0.1.zip) | 1.0.1 | Put a nested list in a `::: tree` container and it is drawn as a tree, its items joined by lines (├── └── │), in the HTML Preview and the PDF. |
| [Math preview](math-preview-1.3.0.zip) | 1.3.0 | While the caret is inside maths, a small window shows it as the Preview will draw it, and redraws it as you type. A Maths tab lists every piece of maths in the document; Select Next/Previous Maths steps through them; Wrap Selection in $ makes maths. Its Options… set where the window opens, its size and its colours. |
| [Header shift](header-shift-2.0.0.zip) | 2.0.0 | Promotes or demotes the selected headings, `#` and underlined alike: Format ▸ Shift Selected Headers ▸ Left and Right, ⌥⌘[ and ⌥⌘]. Its Options… choose what happens when a heading cannot move, and whether its subheadings move with it. Needs **Corvus 0.6.0**. |
| [Smart pairs](smart-pairs-1.0.1.zip) | 1.0.1 | Type `**`, `$` or `(` and the closing is written too, with the caret between. Tab steps out past it, Shift-Tab makes room inside. With text selected, typing the opening wraps the text, and Tab then steps out past the closing and keeps the text. The format shortcuts do the same with nothing selected. The pairs are yours: `~/.corvus/smart-pairs.txt`, one pair per line, the opening and closing text divided by a vertical bar. |
| [Corvus Quill](corvus-quill-0.4.1.zip) | 0.4.1 | A Quill tab beside the text shows the document's images and the drawings waiting in the Quill inbox (`~/Documents/Corvus Quill`) as thumbnails. Drag one into the text and Corvus copies it into the document's image folder and writes the link. Rename an image (its links follow), show it in the Finder or move it to the Trash from the tab. Pairs with the Corvus Quill iPad app, which is still in testing. Needs **Corvus 0.6.5**. |

## Installing one

1. Click the plugin's name above, then **Download raw file** (the ⬇ button) to save the `.zip`.
   Leave it zipped.
2. In Corvus choose **Settings ▸ General ▸ Plugins ▸ Install Plugin…** and pick the `.zip`.
   Corvus shows the plugin's name, version and author and asks before installing. It works at once.

**To update a plugin**, install the newer `.zip` the same way: Corvus asks to replace the version
you have.

To switch a plugin off, untick it in the same list; to remove it, click **Remove…**. Either takes
effect when Corvus next starts (the list offers **Relaunch Corvus**).

A plugin is a program that runs inside Corvus with Corvus's own access to your files, so Corvus
runs only plugins its developer **signed**, and refuses one whose files were changed after
signing. A document can never make Corvus run a plugin.

**Had Tree lists 1.0.0?** It was not signed, so Corvus 0.5.2 stops loading it (Settings says
why). Install 1.0.1 from the table above; it replaces 1.0.0 and works at once.

## Using Corvus Quill

Open a saved document, then the Quill tab: **Window ▸ Quill List**, or the feather icon in the
right-hand panel. The tab has two parts, **This document** (the images it uses) and **Quill** (the
inbox). Click a part's title to fold it, and drag the line between them to share the height.

- **Drag a thumbnail into the text** for an image link where you drop it. Hold ⌘⌥ while dropping
  for the bare file name instead.
- The first time, Corvus asks which folder the document's images go in and writes it into the
  document's metadata (`Image Base Path`). A drawing with the same name as one already there asks
  **Keep Both** or **Replace**.
- Put any drawing in `~/Documents/Corvus Quill` and it appears in the inbox. Files dragged from
  the Finder straight onto the text are placed by Corvus itself, with or without Quill.
- **Pair iPad…** (in the tab, or File ▸ Corvus Quill) is for the Corvus Quill iPad app, which is
  not yet public.

Quill 0.4 needs Corvus 0.6.5: in an older Corvus, Settings says why it cannot start.

## Using Tree lists

```
::: tree **project/**
- `src/`
  - `main.ts`
- `docs/`
  1. Guide
  2. Reference
- `README.md`
:::
```

The words after `tree` are the title, and the top level hangs from it. Without a title the
top-level items are still joined by a line. Numbered lists keep their numbers, checklists keep
their boxes, and in the PDF a long tree breaks across pages between any two rows. A document that
uses `::: tree` still opens without the plugin and shows an ordinary list.

## Using Math preview

Put the caret inside maths — `$x + y$`, `$$\frac{a}{b}$$`, or an environment written bare such as
`\begin{align} … \end{align}` — and a small window shows the maths as the Preview will draw it.

- **Drag** it anywhere; it opens there from then on. **Double-click** it to put it back under the
  maths.
- **Escape** closes it until the caret leaves that maths. A mistake shows in red, with KaTeX's
  message underneath.
- **View ▸ Show Math Preview** switches it off and on. Give it a key in Settings ▸ Keyboard (under
  *Plugins*), or put its **Math** button on the toolbar with View ▸ Customize Toolbar.
- A **Maths** tab in the Navigation panel lists every piece of maths in the document, drawn, with
  its line number; click one to go to it. **Window ▸ Maths List** (⌥⌘5) shows and hides it.
- **Edit ▸ Find ▸ Select Next Maths** (⌘⇧Y) and **Select Previous Maths** (⌥⌘⇧Y) step through
  the maths and open the window on each.
- **Format ▸ Wrap Selection in $** turns the selection into maths.
- Every key can be changed in Settings ▸ Keyboard, under *Plugins*. The list and the Select
  commands need Corvus 0.5.3; in 0.5.2 the tab says so and the rest works.
- **Options…** on its row in Settings ▸ General ▸ Plugins (Corvus 0.5.4): where the window
  opens, its size, whether it takes the editor theme's colours, and whether it is shown. A group
  at the end of **Settings ▸ Editing** chooses what the Maths tab lists.
