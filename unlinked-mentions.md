---
name: Library/iamdangry/Unlinked Mentions
tags: meta/library
description: Finds plain-text mentions of the current page on other pages, and links them with one click, from a panel docked at the bottom of the page.
share.uri: "https://github.com/iamdangry/silverbullet-unlinked-mentions/blob/main/unlinked-mentions.md"
share.mode: pull
---
# Unlinked Mentions

Finds places where other pages mention the current page by name **without linking to it**, and lets you turn each one into a link.

The **Unlinked Mentions** panel docks at the bottom of every page, just like the built-in Linked Mentions. Each row shows the page a mention is on and the line around it, with the mention highlighted:

* **Click the page name** to jump to the mention.
* **Link** turns that one mention into a link.
* **Link all** at the top of the panel links every mention in the list, after asking you to confirm. The command **Unlinked Mentions: Link All** does the same.

Close the panel with its ×, bring it back with **Navigate: Unlinked Mentions**, and move it to another dock (sidebar, modal, top of page) with its dock menu. SilverBullet remembers your choice.

Requires SilverBullet 3.0 or later.

## What counts as a mention
A mention is the page's name, its last path segment (`Orchard` for `Projects/Orchard`), any `aliases` from its frontmatter, or its `displayName`. Matching ignores case and only matches whole words, so `Orchard` matches "orchard's" but not "Orchards".

These parts of a page are never matched: frontmatter, code blocks and inline code, existing wiki links and Markdown links, URLs, images, hashtags, @mentions, `$anchors`, attributes (`[key: value]`), HTML and comments, and `${...}` expressions. Headings are skipped too, unless you turn that off.

A mention becomes `[[Page]]` when the text matches the page name exactly, and `[[Page|text]]` otherwise. This keeps the text you wrote. A mention inside a table cell that would need the `|` form is left out, because the pipe would break the table.

## Excluding pages
An excluded page gets no panel, and its text is never scanned for mentions of other pages. There are two ways to exclude a page.

List it in `excludePages` (see [[#Configuration]]). Each entry is one of:
* an exact page name: `"index"`
* a folder, ending in `/`: `"Journal/"` (every page under it, not the `Journal` page itself)
* a pattern, with `*` matching anything: `"Journal/2025-*"`, `"*/Archive"`

Or opt one page out in its own frontmatter:

```yaml
unlinkedMentions: false
```

## Configuration
Every option is optional. Set them in [[Library/Config]]:

```lua
config.set("unlinkedMentions", {
  minTermLength = 3,          -- ignore names, segments and aliases shorter than this
  matchBasename = true,       -- also match "Orchard" for "Projects/Orchard"
  matchAliases = true,        -- also match frontmatter `aliases` and `displayName`
  skipHeadings = true,        -- never link inside headings
  excludePages = { "Library/" }, -- names, "Folder/"s and "*" patterns; see above
  maxResults = 100,           -- stop after this many mentions
  snippetRadius = 60,         -- characters of context shown around a mention
  useSearch = true,           -- narrow the scan with the space's search index
  searchLimit = 200,          -- max pages each search may return
})
```

### Performance
When the space has a search backend, the plugin asks it which pages contain each name, then checks only those pages. Without one (or with `useSearch = false`) it reads every page in the space each time the panel refreshes. That's fine for a few hundred pages, but on a very large space you may want to dock the panel somewhere it isn't always open.

# Implementation

## Configuration schema
```space-lua
-- boot: true
config.defineCategory {
  name = "Unlinked Mentions",
  description = "Find and link plain-text mentions of the current page.",
  priority = 46,
}

config.define("unlinkedMentions", {
  type = "object",
  properties = {
    minTermLength = {
      type = "number", default = 3,
      description = "Ignore page names, path segments and aliases shorter than this.",
      ui = { category = "Unlinked Mentions", label = "Minimum name length", priority = 1 },
    },
    matchBasename = {
      type = "boolean", default = true,
      description = "Also match the last path segment of a page (\"Orchard\" for \"Projects/Orchard\").",
      ui = { category = "Unlinked Mentions", label = "Match last path segment", priority = 2 },
    },
    matchAliases = {
      type = "boolean", default = true,
      description = "Also match a page's frontmatter aliases and displayName.",
      ui = { category = "Unlinked Mentions", label = "Match aliases", priority = 3 },
    },
    skipHeadings = {
      type = "boolean", default = true,
      description = "Never offer to link mentions inside headings.",
      ui = { category = "Unlinked Mentions", label = "Skip headings", priority = 4 },
    },
    excludePages = {
      type = "array", items = { type = "string" }, default = { "Library/" },
      description = "Pages with no panel and never scanned: exact names (\"index\"), folders ending in / (\"Journal/\"), or patterns with * (\"Journal/2025-*\").",
      ui = { category = "Unlinked Mentions", label = "Excluded pages", priority = 5 },
    },
    maxResults = {
      type = "number", default = 100,
      description = "Stop after this many mentions.",
      ui = { category = "Unlinked Mentions", label = "Maximum mentions", priority = 6 },
    },
    snippetRadius = {
      type = "number", default = 60,
      description = "Characters of context shown on each side of a mention.",
      ui = { category = "Unlinked Mentions", label = "Snippet context", priority = 7 },
    },
    useSearch = {
      type = "boolean", default = true,
      description = "Use the space's search index to find candidate pages instead of reading every page.",
      ui = { category = "Unlinked Mentions", label = "Use search index", priority = 8 },
    },
    searchLimit = {
      type = "number", default = 200,
      description = "Maximum pages each search for a name may return.",
      ui = { category = "Unlinked Mentions", label = "Search page limit", priority = 9 },
    },
  },
})
```

## Finding mentions
```space-lua
-- priority: 10
unlinkedMentions = unlinkedMentions or {}
local um = unlinkedMentions
um.clock = um.clock or 0
um.edits = um.edits or {}

local DEFAULTS = {
  minTermLength = 3,
  matchBasename = true,
  matchAliases = true,
  skipHeadings = true,
  excludePages = { "Library/" },
  maxResults = 100,
  snippetRadius = 60,
  useSearch = true,
  searchLimit = 200,
}

function um.config()
  local c = config.get("unlinkedMentions", {}) or {}
  local merged = {}
  for k, v in pairs(DEFAULTS) do
    if c[k] == nil then merged[k] = v else merged[k] = c[k] end
  end
  return merged
end

-- Parse tree nodes whose text is never a candidate: code, links, markup.
local SKIP = {
  FrontMatter = true, FencedCode = true, CodeBlock = true, InlineCode = true,
  WikiLink = true, Link = true, Image = true, URL = true, NakedURL = true,
  Autolink = true, Hashtag = true, AtMention = true, NamedAnchor = true,
  LuaDirective = true, Comment = true, CommentBlock = true, HTMLBlock = true,
  HTMLTag = true, Attribute = true, TaskState = true, CommandLink = true,
  Escape = true, ProcessingInstructionBlock = true,
}
local HEADINGS = {
  ATXHeading1 = true, ATXHeading2 = true, ATXHeading3 = true,
  ATXHeading4 = true, ATXHeading5 = true, ATXHeading6 = true,
  SetextHeading1 = true, SetextHeading2 = true,
}

-- A letter or digit: ASCII word characters, plus any cased non-ASCII letter.
-- Uncased characters (typographic quotes, dashes, CJK) count as boundaries.
local function isWordChar(ch)
  if ch == nil or ch == "" then return false end
  if ch:match("[%w_]") then return true end
  return ch:byte(1) > 127 and ch:lower() ~= ch:upper()
end

-- A Lua pattern for a glob where `*` matches anything
local function globPattern(glob)
  return "^" .. glob:gsub("[%^%$%(%)%%%.%[%]%+%-%?]", "%%%0"):gsub("%*", ".*") .. "$"
end

-- Whether `excludePages` covers a page: "Folder/" covers the pages under it,
-- an entry with "*" is a pattern, and anything else names one page.
function um.isExcluded(pageName, c)
  c = c or um.config()
  for _, entry in ipairs(c.excludePages or {}) do
    if type(entry) == "string" and entry ~= "" then
      if entry:sub(-1) == "/" then
        if pageName:sub(1, #entry) == entry then return true end
      elseif entry:find("*", 1, true) then
        if pageName:match(globPattern(entry)) then return true end
      elseif pageName == entry then
        return true
      end
    end
  end
  return false
end

-- Pages that opted out with `unlinkedMentions: false` in their frontmatter
local function optedOut()
  local set = {}
  for _, name in ipairs(query[[from p = index.pages() where p.unlinkedMentions == false select p.name]]) do
    set[name] = true
  end
  return set
end

-- The names a page goes by, longest first so "Orchard Plan" wins over "Orchard".
function um.terms(pageName, c)
  c = c or um.config()
  local list, seen = {}, {}
  local function add(t)
    if type(t) ~= "string" then return end
    t = t:match("^%s*(.-)%s*$")
    if #t < c.minTermLength then return end
    local key = t:lower()
    if seen[key] then return end
    seen[key] = true
    table.insert(list, t)
  end
  add(pageName)
  if c.matchBasename then
    add(pageName:match("([^/]+)$"))
  end
  if c.matchAliases then
    local meta = (query[[from p = index.pages() where p.name == pageName limit 1]])[1]
    if meta then
      local aliases = meta.aliases
      if type(aliases) == "string" then
        add(aliases)
      elseif type(aliases) == "table" then
        for _, a in ipairs(aliases) do add(a) end
      end
      add(meta.displayName)
    end
  end
  table.sort(list, function(a, b) return #a > #b end)
  return list
end

-- Plain-text leaves of the parse tree, with whether each sits in a table cell.
local function textLeaves(node, inTable, skipHeadings, out)
  if node.type == nil then
    if node.text and node.from then
      table.insert(out, { from = node.from, to = node.to, inTable = inTable })
    end
    return out
  end
  if SKIP[node.type] or (skipHeadings and HEADINGS[node.type]) then
    return out
  end
  local cell = inTable or node.type == "TableCell" or node.type == "TableHeader"
  for _, child in ipairs(node.children or {}) do
    textLeaves(child, cell, skipHeadings, out)
  end
  return out
end

-- The wiki link that replaces `matched` on its way to `pageName`.
function um.linkFor(pageName, matched)
  if matched == pageName then
    return "[[" .. pageName .. "]]"
  end
  return "[[" .. pageName .. "|" .. matched .. "]]"
end

-- Every linkable mention of `terms` in `text`, in document order. Offsets are
-- 0-based and end-exclusive, the same as the parse tree and the editor.
function um.scanText(text, pageName, terms, c)
  c = c or um.config()
  -- The parser reads "\r\n" as one character, so its offsets drift on pages
  -- with Windows line endings. Scan an LF copy and map offsets back at the end.
  local crlf = {}
  if text:find("\r\n", 1, true) then
    local init = 1
    while true do
      local s = text:find("\r\n", init, true)
      if not s then break end
      -- Where this line's "\n" sits in the LF copy
      table.insert(crlf, s - 1 - #crlf)
      init = s + 2
    end
    text = text:gsub("\r\n", "\n")
  end
  -- An offset in the LF copy, moved past every "\r" removed before it
  local function original(pos)
    local lo, hi = 1, #crlf
    while lo <= hi do
      local mid = math.floor((lo + hi) / 2)
      if crlf[mid] < pos then lo = mid + 1 else hi = mid - 1 end
    end
    return pos + lo - 1
  end

  -- Case-insensitive when lowercasing keeps offsets stable (it nearly always does)
  local hay = text:lower()
  local lowered = #hay == #text
  if not lowered then hay = text end
  local needles = {}
  for i, t in ipairs(terms) do
    needles[i] = lowered and t:lower() or t
  end

  local found = {}
  local function overlaps(from, to)
    for _, m in ipairs(found) do
      if from < m.to and to > m.from then return true end
    end
    return false
  end

  local leaves = textLeaves(markdown.parseMarkdown(text), false, c.skipHeadings, {})
  for _, leaf in ipairs(leaves) do
    local segment = hay:sub(leaf.from + 1, leaf.to)
    for _, needle in ipairs(needles) do
      local init = 1
      while true do
        local s, e = segment:find(needle, init, true)
        if not s then break end
        local from = leaf.from + s - 1
        local to = leaf.from + e
        local before = text:sub(from, from)
        local after = text:sub(to + 1, to + 1)
        if not isWordChar(before) and not isWordChar(after) and not overlaps(from, to) then
          local matched = text:sub(from + 1, to)
          local replacement = um.linkFor(pageName, matched)
          -- A "|" inside a table cell would split the cell
          if not (leaf.inTable and replacement:find("|", 1, true)) then
            table.insert(found, {
              from = from, to = to, matched = matched, replacement = replacement,
            })
          end
        end
        init = e + 1
      end
    end
  end
  table.sort(found, function(a, b) return a.from < b.from end)
  for _, m in ipairs(found) do
    m.from, m.to = original(m.from), original(m.to)
  end
  return found
end

-- The line around a mention, trimmed to `radius` characters each side, with the
-- mention's offsets inside it for highlighting.
function um.snippet(text, from, to, radius)
  local startPos = math.max(0, from - radius)
  local before = text:sub(startPos + 1, from)
  local lastNl = before:match(".*()\n")
  local clippedStart = lastNl == nil and startPos > 0
  if lastNl then
    before = before:sub(lastNl + 1)
  end
  local after = text:sub(to + 1, to + radius)
  local nl = after:find("\n", 1, true)
  local clippedEnd = nl == nil and to + radius < #text
  if nl then
    after = after:sub(1, nl - 1):gsub("\r$", "")
  end
  local lead = before:match("^%s*")
  before = before:sub(#lead + 1)
  if clippedStart then
    before = "…" .. before
  else
    -- The row already says where the mention is; drop list, task and quote markers
    before = before:gsub("^[-*+]%s+%[.?%]%s+", "")
      :gsub("^[-*+]%s+", "")
      :gsub("^%d+[.)]%s+", "")
      :gsub("^>%s*", "")
  end
  if clippedEnd then after = after .. "…" end
  local s = #before
  local snippet = before .. text:sub(from + 1, to) .. after
  return snippet, { { s, s + (to - from) } }
end

-- Pages that may mention one of `terms`: from the search index when there is
-- one, otherwise every page in the space.
function um.candidatePages(terms, c)
  if c.useSearch then
    local ok, status = pcall(search.status)
    if ok and status and status.backend and status.capabilities then
      local modes = {}
      for _, m in ipairs(status.capabilities.modes or {}) do modes[m] = true end
      local mode = (modes.phrase and "phrase") or (modes.words and "words") or nil
      if mode then
        local pages, list, complete = {}, {}, true
        for _, term in ipairs(terms) do
          local okFind, result = pcall(search.find, term, {
            mode = mode, scope = "all", limit = c.searchLimit,
          })
          if not okFind or not result or result.partial then
            complete = false
            break
          end
          for _, item in ipairs(result.items or {}) do
            if not pages[item.page] then
              pages[item.page] = true
              table.insert(list, item.page)
            end
          end
        end
        if complete then
          -- Search indexing lags a moment behind edits; the page index doesn't
          for _, name in ipairs(query[[from p = index.pages() order by p.lastModified desc limit 20 select p.name]]) do
            if not pages[name] then
              pages[name] = true
              table.insert(list, name)
            end
          end
          return list
        end
      end
    end
  end
  return query[[from p = index.pages() select p.name]]
end

-- Every link this plugin writes is logged, so a mention found before it can
-- still be located after it: a link earlier on the same page shifts the
-- mention's offsets, and a link over the mention itself means it's done.
local function recordEdit(page, from, to, length)
  um.clock = um.clock + 1
  table.insert(um.edits, { page = page, from = from, to = to, length = length, clock = um.clock })
  if #um.edits > 1000 then table.remove(um.edits, 1) end
end

-- Where mention `m` sits now, or nil when a later link already covers it
local function currentRange(m)
  local from, to = m.from, m.to
  for _, e in ipairs(um.edits) do
    if e.page == m.page and e.clock > (m.seen or 0) then
      if e.to <= from then
        local delta = e.length - (e.to - e.from)
        from, to = from + delta, to + delta
      elseif e.from < to then
        return nil
      end
    end
  end
  return from, to
end

-- Unlinked mentions of `pageName` across the space, grouped in page order, and
-- whether the list stopped at `maxResults`.
function um.find(pageName)
  local c = um.config()
  pageName = pageName or editor.getCurrentPage()
  local off = optedOut()
  if off[pageName] or um.isExcluded(pageName, c) then return {} end
  local terms = um.terms(pageName, c)
  if #terms == 0 then return {} end
  local lowerTerms = {}
  for i, t in ipairs(terms) do lowerTerms[i] = t:lower() end

  local candidates = um.candidatePages(terms, c)
  table.sort(candidates)
  local results = {}
  for _, name in ipairs(candidates) do
    if name ~= pageName and not off[name] and not um.isExcluded(name, c) then
      local ok, text = pcall(space.readPage, name)
      -- Links written after this point are replayed onto these offsets
      local seen = um.clock
      if ok and type(text) == "string" then
        -- Cheap check before parsing the page
        local lower = text:lower()
        local any = false
        for _, t in ipairs(lowerTerms) do
          if lower:find(t, 1, true) then any = true break end
        end
        if any then
          for _, m in ipairs(um.scanText(text, pageName, terms, c)) do
            local snippet, highlights = um.snippet(text, m.from, m.to, c.snippetRadius)
            m.page = name
            m.target = pageName
            m.seen = seen
            m.snippet = snippet
            m.highlights = highlights
            table.insert(results, m)
          end
        end
      end
    end
    if #results > c.maxResults then break end
  end
  -- Drop mentions linked since their page was read: a scan can overlap a link
  local fresh, truncated = {}, false
  for _, m in ipairs(results) do
    if currentRange(m) then
      if #fresh >= c.maxResults then
        truncated = true
        break
      end
      table.insert(fresh, m)
    end
  end
  return fresh, truncated
end

-- Links `mentions` (all on `pageName`) whose text is still where the log says
-- it is; returns how many it linked. Run it through `um.enqueue`.
function um.linkInPage(pageName, mentions)
  local text = space.readPage(pageName)
  local ranges = {}
  for _, m in ipairs(mentions) do
    local from, to = currentRange(m)
    if from and text:sub(from + 1, to) == m.matched then
      table.insert(ranges, { from = from, to = to, replacement = m.replacement })
    end
  end
  if #ranges == 0 then return 0 end
  -- Last first, so each edit leaves the offsets of the ones before it intact
  table.sort(ranges, function(a, b) return a.from > b.from end)
  for _, r in ipairs(ranges) do
    text = text:sub(1, r.from) .. r.replacement .. text:sub(r.to + 1)
  end
  space.writePage(pageName, text)
  for _, r in ipairs(ranges) do
    recordEdit(pageName, r.from, r.to, #r.replacement)
  end
  return #ranges
end

function um.refresh()
  event.dispatch("unlinkedMentions:changed")
end

-- Link jobs run one at a time. Two at once would both read a page before
-- either wrote it, and the second write would undo the first.
local queue, running = {}, false
function um.enqueue(job)
  table.insert(queue, job)
  if running then return end
  running = true
  while #queue > 0 do
    local ok, err = pcall(table.remove(queue, 1))
    if not ok then
      editor.flashNotification("Unlinked Mentions: " .. tostring(err), "error")
    end
  end
  running = false
  um.refresh()
end

local function plural(n, word)
  return n .. " " .. word .. (n == 1 and "" or "s")
end

-- Links every unlinked mention of `target` (default: the current page).
function um.linkAll(target)
  target = target or editor.getCurrentPage()
  local byPage, order, total = {}, {}, 0
  for _, m in ipairs(um.find(target)) do
    if not byPage[m.page] then
      byPage[m.page] = {}
      table.insert(order, m.page)
    end
    table.insert(byPage[m.page], m)
    total = total + 1
  end
  if total == 0 then
    editor.flashNotification("No unlinked mentions of " .. target)
    return
  end
  if not editor.confirm("Link " .. plural(total, "mention") .. " of \"" .. target ..
      "\" on " .. plural(#order, "page") .. "?") then
    return
  end
  um.enqueue(function()
    local linked = 0
    for _, page in ipairs(order) do
      linked = linked + um.linkInPage(page, byPage[page])
    end
    editor.flashNotification("Linked " .. plural(linked, "mention") .. " on " .. plural(#order, "page"))
  end)
end
```

## Panel and commands
```space-lua
-- priority: -1
local um = unlinkedMentions

local function plural(n, word)
  return n .. " " .. word .. (n == 1 and "" or "s")
end

-- The snippet as Markdown, with the mention itself in bold
local function highlighted(m)
  local s, e = m.highlights[1][1], m.highlights[1][2]
  return m.snippet:sub(1, s) .. "**" .. m.snippet:sub(s + 1, e) .. "**" .. m.snippet:sub(e + 1)
end

-- The source page as a path: a muted folder, then the page name, linking to the mention
local function mentionSource(m)
  local folder, leaf = m.page:match("^(.*/)([^/]+)$")
  return widget.new {
    markdown = (folder or "") .. markdown.link(m.page .. "@" .. m.from, leaf or m.page),
    cssClasses = { "sb-mention-source" },
    evaluate = false,
  }
end

-- The panel redraws only once clicking pauses, so mark a clicked row at once:
-- its button reads "Linked" and can't be pressed again, and the row dims.
local buttonCount = 0
local function markLinked(id)
  pcall(function()
    local button = js.window.document.getElementById(id)
    if not button then return end
    button.disabled = true
    button.textContent = "Linked"
    local row = button.closest("li")
    if row then row.classList.add("um-linked") end
  end)
end

local function linkButton(m)
  buttonCount = buttonCount + 1
  local id = "um-link-" .. buttonCount
  return widgets.button("Link", function()
    markLinked(id)
    um.enqueue(function()
      if um.linkInPage(m.page, { m }) == 0 then
        editor.flashNotification("Already linked, or " .. m.page .. " changed since it was scanned")
      end
    end)
  end, { id = id, class = "um-link-button", title = "Replace with " .. m.replacement })
end

-- The panel's Markdown for `pageName`, or "" when nothing mentions it.
function um.panelMarkdown(pageName)
  local mentions, truncated = um.find(pageName)
  if #mentions == 0 then return "" end
  local pages, seen = 0, {}
  for _, m in ipairs(mentions) do
    if not seen[m.page] then
      seen[m.page] = true
      pages = pages + 1
    end
  end
  local summary = plural(#mentions, "mention") .. (truncated and "+" or "") ..
    " on " .. plural(pages, "page")
  local lines = {
    widget.new { markdown = summary, cssClasses = { "um-summary" }, evaluate = false } ..
      " " .. widgets.button("Link all", function() um.linkAll(pageName) end,
        { class = "um-link-button", title = "Link every mention of " .. pageName }),
    "",
  }
  for _, m in ipairs(mentions) do
    local snippet = widget.markdownSummary(highlighted(m), { sourcePage = m.page })
    table.insert(lines, "* " .. mentionSource(m) .. " — " .. snippet .. " " .. linkButton(m))
  end
  return table.concat(lines, "\n")
end

view.define {
  name = "unlinkedMentions",
  title = "Unlinked Mentions",
  command = "Navigate: Unlinked Mentions",
  menu = { location = "view", group = "1_views", order = 3, label = "Unlinked Mentions" },
  dock = "page-bottom",
  supportedDocks = { "page-top", "page-bottom", "lhs", "rhs", "bhs", "modal" },
  defaultOpen = true,
  refreshOnOpen = true,
  refreshOn = { "unlinkedMentions:changed" },
  content = function()
    -- Documents (PDFs, images) have no name worth looking for in prose
    if not string.match(editor.getCurrentPath() or "", "%.md$") then
      return ""
    end
    local md = um.panelMarkdown(editor.getCurrentPage())
    if md == "" then return "" end
    return widget.markdown(md)
  end,
}

command.define {
  name = "Unlinked Mentions: Link All",
  requireMode = "rw",
  run = function()
    um.linkAll()
  end,
}
```

```space-style
.um-summary {
  font-family: var(--ui-font);
  font-size: 0.8em;
  color: var(--subtle-color);
}

:is(#sb-main, body) button.um-link-button {
  font-family: var(--ui-font);
  font-size: 0.75em;
  padding: 0.05em 0.6em;
  margin-left: 0.3em;
  vertical-align: middle;
}

:is(#sb-main, body) button.um-link-button:disabled {
  cursor: default;
  opacity: 0.6;
}

/* A mention just linked, until the panel redraws without it */
.um-linked {
  opacity: 0.45;
}
```
