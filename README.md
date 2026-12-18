# Figma Design System Copilot

An AI skill for the Figma agent (and Claude) that works on the frames you select:

1. **Audit and bind**: finds hard-coded colors, spacing and radius and binds them to your variables. Dry-run first, role-aware matching, skips logos and device mockups, reports orphan values instead of inventing tokens.
2. **Dark mode**: generates a Dark palette from your color variables (OKLCH, WCAG contrast checks, keeps text on brand fills readable, library-aware).
3. **Responsive**: turns a desktop frame into Tablet (768) and Mobile (375) clones. The original is never edited.

![Dark mode](images/cover-1-dark-mode.png)
![Responsive](images/cover-2-responsive.png)
![Bind to tokens](images/cover-3-bind-to-tokens.png)

## Install in Figma (works on every plan, including Starter)

1. Download [`figma/figma-design-system-copilot.md`](figma/figma-design-system-copilot.md).
2. Open any Figma Design file and open the Figma agent (chat sidebar).
3. In the prompt box click **Add context → Skills → Add skill → Upload a file**.
4. Pick the downloaded `.md` file, review name and description, click **Add**.
5. Select a frame and type `/figma-design-system-copilot` followed by what you want, for example:
   - `audit this frame and bind raw values to my variables`
   - `generate a dark mode for the Color collection`
   - `make Tablet and Mobile versions of this frame`

## Install in Claude Code / Claude

Download [`claude-skill.zip`](claude-skill.zip), unzip it, and copy the `figma-design-system-copilot` folder into `~/.claude/skills/`. Connect the Figma MCP server. The same content (SKILL.md, references, scripts) is also inside the single Figma file above.

## Known limits

- **Starter plan**: only one variable mode per collection, so a real Light/Dark switch is impossible. The skill falls back to a separate "Color Dark" (named after your collection) collection and a rebound copy of the frame.
- Variables from a published library cannot get a new mode in the consuming file; apply Dark mode in the library file.
- Responsive output is heuristic: complex dashboards, charts and illustrations need review. Navigation is hidden on small screens; the hamburger menu is not generated.
- Binding covers colors, spacing and radius. Stroke width and typography are only audited.

## License
MIT (see LICENSE). Copyright (c) 2026 ramin1997o
