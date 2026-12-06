# silverbullet-unlinked-mentions

A [SilverBullet](https://silverbullet.md) library that finds plain-text mentions of the current page on other pages, and turns them into links with one click.

An **Unlinked Mentions** panel docks at the bottom of each page, under the built-in Linked Mentions. Each row shows the page a mention is on and the line around it, with the mention in bold:

* Click the page name to jump to the mention.
* **Link** turns that one mention into `[[Page]]` (or `[[Page|text]]`, keeping the text you wrote).
* **Link all** links every mention in the list, after asking you to confirm.

Requires **SilverBullet 3.0** or later. It uses 3.0's docked views (`view.define` with `dock = "page-bottom"`), which replaced the `hooks:renderBottomWidgets` event that 2.x widgets used.

## Install

Run **Library: Install** from the command palette and paste:

```text
https://github.com/iamdangry/silverbullet-unlinked-mentions/blob/main/unlinked-mentions.md
```

The library installs as `Library/iamdangry/Unlinked Mentions`. Run **Library: Update** to pull new versions.

## Use

* The panel opens on every page that has unlinked mentions. If none are found, it doesn't appear.
* Close it with its ×, and bring it back with **Navigate: Unlinked Mentions**. Its dock menu moves it to the sidebar, a modal or the top of the page.
* **Unlinked Mentions: Link All** links every mention of the current page across the space.

## What it matches

Matches are the page's name, its last path segment (`Orchard` for `Projects/Orchard`), and its frontmatter `aliases` and `displayName`. Matching ignores case and only matches whole words.

It never touches frontmatter, code, existing links, URLs, images, hashtags, @mentions, anchors, attributes, HTML, comments, `${...}` expressions or headings. Matching runs on SilverBullet's own Markdown parse tree, not on regular expressions over raw text.

A mention in a table cell that would need the `[[Page|text]]` form is skipped, because the `|` would break the table.

Before linking, each mention is checked against the page's current text. A mention whose text has moved since the scan is left alone, and the panel refreshes.

## Exclude pages

An excluded page gets no panel, and its text is never scanned for mentions of other pages. List pages in the `excludePages` option. Each entry is an exact name (`"index"`), a folder ending in `/` (`"Journal/"`), or a pattern with `*` (`"Journal/2025-*"`). Or add `unlinkedMentions: false` to a single page's frontmatter.

```lua
config.set("unlinkedMentions.excludePages", { "Library/", "index", "Journal/2025-*" })
```

## Configure

Set any option in `Library/Config`, or in the Configuration tab under **Unlinked Mentions**:

```lua
config.set("unlinkedMentions", {
  minTermLength = 3,
  matchBasename = true,
  matchAliases = true,
  skipHeadings = true,
  excludePages = { "Library/" },
  maxResults = 100,
  snippetRadius = 60,
  useSearch = true,
  searchLimit = 200,
})
```

[unlinked-mentions.md](unlinked-mentions.md) documents each option.

## Performance

When your space has a search backend, the plugin uses it to find which pages contain the names, and only reads those pages. Otherwise it reads every page each time the panel refreshes. That's fine for small and medium spaces. On very large spaces without search, dock the panel somewhere you open only on demand.

## Credits

Inspired by [kiefeng/sb-unlinked-mentions](https://github.com/kiefeng/sb-unlinked-mentions).
