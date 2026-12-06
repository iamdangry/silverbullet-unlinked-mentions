# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A SilverBullet **3.0+** library, shipped as one Markdown page: [unlinked-mentions.md](unlinked-mentions.md). Users install it with **Library: Install** using the GitHub URL in its `share.uri`, and it lands in their space as `Library/iamdangry/Unlinked Mentions`. The page holds the user-facing docs (top half) and the code (`space-lua` and `space-style` fences under `# Implementation`). [README.md](README.md) repeats the docs for GitHub.

There is no build, package manager or test suite. Space Lua only runs inside SilverBullet, so system Lua is no substitute for testing.

## Developing and testing

Develop against the live space through the SilverBullet MCP server (space **Claude MCP**). Load its `Space Lua` skill (`help` with topic `Space Lua`) before changing code.

1. Edit [unlinked-mentions.md](unlinked-mentions.md) locally.
2. Apply the same change to the installed page `Library/iamdangry/Unlinked Mentions` with the MCP `edit` tool (or `write` with `ifRevision`). The result says whether the scripts reloaded without errors.
3. Confirm both copies match: the revision the MCP returns is `sha256:<hash>`, which must equal `sha256sum unlinked-mentions.md`.
4. Lint: `space.lint("Library/iamdangry/Unlinked Mentions")` should return `[]`.
5. Test with scratch pages under `UMTest/`, and delete them afterwards.

Useful calls through the MCP `lua` tool:

- `unlinkedMentions.find("Target/Page")` lists what the panel would show, and `unlinkedMentions.scanText(text, target, terms)` tests matching on a string.
- `index.awaitPendingChanges()` waits until writes are indexed, and `editor.awaitRender()` waits for the page to render.
- The runtime is a real browser client, so the DOM can drive the panel: `js.window.document.querySelectorAll("button.um-link-button").item(i).click()`.
- Sleep: `js.new(js.window.Promise, function(r) js.window.setTimeout(r, ms) end)` (Space Lua awaits returned promises).
- `editor.confirm` blocks a headless run. Stub it for the call (`editor.confirm = function() return true end`) and restore it afterwards.
- MCP `screenshot` with `fullPage: true` shows the docked panel.

## Architecture

Three `space-lua` blocks, which load by priority:

1. **Configuration schema** (`-- boot: true`) runs `config.defineCategory` and `config.define("unlinkedMentions", …)`. An option has to be updated in four places: this schema, `DEFAULTS` in the next block, the Lua example in the page's docs, and the README.
2. **Finding mentions** (`-- priority: 10`) defines the global `unlinkedMentions` namespace, used as the local `um`.
   - `um.terms` collects the names to look for: page name, last path segment, frontmatter `aliases` and `displayName`, longest first.
   - `um.candidatePages` gets candidate pages from `search.find` (phrase mode), and also adds the 20 most recently modified pages because search indexing lags behind writes. With no search backend, it falls back to every page.
   - `um.scanText` walks `markdown.parseMarkdown` and only matches inside plain-text leaves. The `SKIP` and `HEADINGS` node sets keep links, code, attributes and similar out.
   - `um.find` applies exclusions (`excludePages` and frontmatter `unlinkedMentions: false`), reads the pages and builds snippets.
   - Linking goes through `um.enqueue`, a one-at-a-time queue that runs `um.linkInPage`. An in-memory edit log (`um.edits`, `um.clock`, `currentRange`) carries each scanned mention's offsets past the links written since its page was read.
3. **Panel and commands** (`-- priority: -1`): `view.define { name = "unlinkedMentions", dock = "page-bottom", content = … }` renders `um.panelMarkdown`, which combines `widgets.button` and `widget.markdownSummary` widgets. It also defines the **Unlinked Mentions: Link All** command. A `space-style` block follows.

## SilverBullet 3 facts this code depends on

- Bottom-of-page widgets are navigator views (`view.define` with `dock = "page-bottom"`), and the 2.x `hooks:renderBottomWidgets` event is gone. The built-in examples live in `Library/Std/Widgets/Widgets` in the space.
- Space Lua strings are JS strings. `#s`, `s:sub` and `s:find` count UTF-16 code units, and parse-tree `from`/`to` are 0-based and end-exclusive in the same units. `string.lower` is Unicode-aware, but `%w` is ASCII-only.
- `markdown.parseMarkdown` reads `\r\n` as one character, while `space.readPage` keeps the `\r`. `scanText` therefore scans an LF copy and maps offsets back (`original()`). Writes preserve CRLF. Users' pages often have CRLF (this repo uses `core.autocrlf=true`).
- `[[Page\|alias]]` inside a table cell does not parse as a link, so mentions in tables that need the `|` form are skipped.
- A content view's `space.readPage` calls are tracked and trigger redraws, but `config` and Lua globals are not. Redraws are debounced while clicks keep coming, which is why the **Link** button marks its row "Linked" straight away through the DOM (`markLinked`).
- Each link rewrites the whole page (`space.readPage`, then `space.writePage`). Running two links at once would lose one, which is why every write must go through `um.enqueue`.

## Gotchas

- When generating Lua through shell heredocs or Python, escape sequences such as `"\r\n"` can turn into raw control characters. Check with `grep -c $'\r' unlinked-mentions.md`, which should print `0`.
- `search.find` returns several items per page. Without `include`, it also drops pages hidden by page decorations.
