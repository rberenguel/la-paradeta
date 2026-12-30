# Paradeta — `projects.md` Entry Style

When adding or editing project cards in `projects.md`, keep entries concise and strictly aligned with the parser in `script.js` and recent cards (`ves-a`, `Pixeled`, `pipix`, `intercalat`).

## Card Structure

```markdown
# [Project Name]()

[Github](https://github.com/rberenguel/...)
[Use](https://mostlymaths.net/...)

One or two crisp, punchy sentences (~30–50 words max) saying what it is and what makes it interesting.

![](media/project-name.png)

#pwa
#mobile
#202612.14
```

## Rules

- **Header:** Always `# [Name]()` (empty parentheses). Append new cards to the end of `projects.md`.
- **Action links:** Place `[Label](url)` lines immediately below the header (e.g. `[Github](...)`, plus `[Use](...)`, `[Play](...)`, `[Video](...)`, `[Demo](...)`, or `[Example](...)` — these map to Iconoir icons).
- **Description:** **1–2 short, punchy sentences (~30–50 words max)** in a single paragraph. Never write multi-sentence dissertations or exhaustive feature lists.
  - Inline formatting parsed by `script.js` is `*bold*` and `_italic_` only; use raw HTML for links (`<a href="...">...</a>`), code (`<code>...</code>`), and `&amp;`.
- **Media (optional):** `![](media/file.png)` for screenshots, or `![icon,#hex](media/file.png)` for an icon on a solid background.
- **Tags:** One `#tag` per line at the bottom (reuse existing tags like `#pwa`, `#game`, `#mobile`, `#rust`, `#wasm`, `#chrome-extension`, `#pico`, `#c`, `#hardware`, `#llm`, `#wip`, etc.), ending with the date sort tag `#YYYYMM.N` (increment `N` from the latest entry in that month).
