---
name: figma-design-system-copilot
description: Audits selected Figma frames for design-system drift and fixes it. Use when the user wants to (1) find and bind hard-coded colors, spacing, radius, typography and effects to variables/styles/components, (2) generate a professional Dark mode (or any extra theme) for color variables, or (3) turn desktop frames into responsive/adaptive Tablet and Mobile versions. Also for design-system health reports, contrast checks, naming cleanup and unused-token detection. Dry-run first, never edits originals for responsive work.
---

# Figma Design System Copilot

Three core workflows + extras. Always run on **selected frames / given node IDs**, never on the whole file unless asked.

## 0. Prerequisites and ground rules

1. Load `figma-use` (mandatory before every `use_figma`) and `figma-generate-library` when creating variables/modes. Include these in `skillNames`.
2. Call `create_session` first if available; pass the `sessionId` along.
3. **Non-destructive by default.** Never edit the user's original frames in place for responsive work (duplicate them). For binding, do a **dry-run report first**, show the summary, ask for confirmation, then apply. Offer to `save_file_version` ("Before DS Copilot") before any bulk mutation.
4. **Discover before you act.** Read local variable collections, styles, and library variables (`get_libraries`, `search_design_system`, `get_variable_defs`). Match the project's naming and structure; never impose a new one.
5. Return only IDs + counts from scripts (see `figma-use` rules 15, 19–21). Large reports: group by value, cap examples to 5 node IDs per group.
6. Take one screenshot after a visual change; compare before/after.
7. Ask the user (briefly) only when ambiguous: which collection is the source of truth, and how aggressive matching should be (exact / nearest).

## Workflow A — Audit & Bind to the design system

Read the section "REFERENCE: references/audit-and-bind.md" below and use `scripts/audit.js`, `scripts/bind.js`.

Steps:
1. **Build the token index**: local + enabled-library variables (COLOR, FLOAT, STRING), text styles, effect styles, grid styles. Resolve aliases to concrete values in the *default mode*. Prefer **semantic** tokens over primitives when both match (`color/text/primary` over `gray/900`); never bind to a primitive from a design-level frame if a semantic equivalent exists.
2. **Audit** selection (`scripts/audit.js`): for every node list unbound properties — fills, strokes, text color, itemSpacing, padding*, cornerRadius(es), strokeWeight, fontSize/lineHeight/letterSpacing (when no text style), effects without style. Also detect: detached instances, local components that duplicate library components, off-grid spacing (not on the 4/8 scale).
3. **Match** each unbound value:
   - exact match → auto-bind (confidence high)
   - within tolerance (color ΔE ≤ 3 in OKLab; spacing/radius ±1px or nearest scale step) → propose (medium)
   - no match → list as "orphan value" and suggest either a new token or snapping to nearest. Never invent tokens silently.
   - Context matters: pick the token by **role** (text fill → `text/*` scope, frame fill → `surface/*`/`bg/*`, stroke → `border/*`) using variable `scopes` and names, not just by value equality.
4. **Report** (dry run): totals, per-group table (value → proposed token → #nodes → confidence), orphans, components that could replace raw frames.
5. **Apply** (`scripts/bind.js`) in batches per frame; return mutated IDs. Re-run audit to prove the remaining count is 0 / list leftovers.
6. Optional: swap raw look-alike frames for library component instances (`search_design_system`), only with confirmation.

## Workflow B — Dark mode generation

Read the section "REFERENCE: references/dark-mode.md" below and use `scripts/dark-palette.js`.

Principles (do not simply invert RGB):
- Work in **OKLCH**. Dark surfaces are elevated by *lightness*, not shadow; text is off-white, never pure `#FFF` on pure `#000`.
- **Check `collection.remote` first.** Variables from a published library cannot get a new mode in the consumer file. Only run a dry-run there, then tell the user to apply the result in the library file (or give them the script + table). If the library already has a Dark mode, just apply it with `setExplicitVariableModeForCollection`.
- **Starter (free) plan allows only one mode per collection**: `addMode` throws "Limited to 1 modes only". Catch it and use the fallback in the dark-mode reference (separate `<Name> Dark` collection + rebind a cloned frame) and tell the user a real Light/Dark switch needs a paid plan.
- Two-layer systems (primitives → semantic): add the Dark mode **to the semantic collection** and re-alias to a different primitive step (e.g. `gray/50 → gray/950`). Only generate new primitive steps if the scale lacks them.
- One-layer systems: compute a new value per variable and `setValueForMode`.
- Reduce chroma 10–25 % for large brand/status surfaces, raise lightness of accent/text colors for contrast.
- **Verify** WCAG: text ≥ 4.5:1, large text/UI ≥ 3:1 against its paired surface. Auto-fix by nudging L until it passes; report every pair and any manual-review items.
- Keep semantic roles consistent: `bg/surface/raised` lighter than `bg/surface/base` in dark.
- Preserve alpha, never touch non-color variables, skip variables explicitly marked "same in both" (names containing `static`, `on-brand`, or user-provided list).
- Then **apply the mode to a duplicated frame** and screenshot light vs dark side by side for the user to review.

## Workflow C — Responsive / adaptive adaptation

Read the section "REFERENCE: references/responsive.md" below and use `scripts/responsive.js`.

Ask once: **responsive** (fluid, one layout stretches) or **adaptive** (distinct layouts per breakpoint)? Default: adaptive frames at Desktop 1440 → Tablet 768 → Mobile 375, each built with auto-layout using FILL/HUG so they are also fluid inside their range.

Steps:
1. Analyse the source frame: section structure, grids, nav, repeated cards, images, tables, modals, text scale.
2. **Normalize**: convert absolute-positioned groups into auto-layout (infer direction/gap/padding from geometry). Fix sizing (FILL for content, HUG for controls, min/max widths).
3. **Create breakpoint clones** (never mutate the original) and apply the pattern rules table in the section "REFERENCE: references/responsive.md" below (columns collapse, row→column, nav→hamburger, sidebar→drawer/bottom bar, tables→cards, hero scale, tap targets ≥ 44px, gutters 16/24/40 etc.).
4. Prefer **variable modes** for breakpoints (a `Breakpoint` collection with Desktop/Tablet/Mobile for spacing, type size, columns, radius) and `setExplicitVariableModeForCollection` on each frame, so one component set serves all sizes. Create the collection if missing, bound to existing scale values.
5. Screenshot each breakpoint, check for clipping/overflow/overlap, fix, return IDs and a change log ("what changed and why").

## Extras (offer after the main task)

See the section "REFERENCE: references/extras.md" below: contrast/accessibility audit, naming linter, unused/duplicate token cleanup, token documentation frame, missing text-style detection, spacing-scale normalization, component-coverage report, multi-brand/theme generation, CSS/JSON/Tailwind token export, before/after diff report.

## Output style

Short summary first (what was found/changed, counts), then a compact table, then the next recommended step. Be explicit about anything you skipped or could not verify. Reply in the user's language.

# REFERENCE: references/audit-and-bind.md

# Audit & Bind — details

## Token index sources (in priority order)
1. Local variable collections (`getLocalVariableCollectionsAsync`).
2. Enabled library variables: `get_libraries` → `search_design_system` → `figma.variables.importVariableByKeyAsync(key)` to make them bindable.
3. Text / effect / grid styles (local + library; `importStyleByKeyAsync`).
4. Components (for replacing raw look-alikes).

## Choosing the right token (value alone is not enough)
| Property | Prefer scopes | Prefer names |
|---|---|---|
| Frame/shape fill | FRAME_FILL, SHAPE_FILL | `bg/*`, `surface/*` |
| Text fill | TEXT_FILL | `text/*`, `fg/*` |
| Stroke | STROKE_COLOR | `border/*`, `stroke/*` |
| Gap / padding | GAP | `space/*`, `spacing/*` |
| Radius | CORNER_RADIUS | `radius/*` |
| Stroke width | STROKE_FLOAT | `border-width/*` |

If two semantic tokens have the same value (e.g. `text/primary` and `icon/primary`), choose by node role (TEXT → text; vector inside icon-named frame → icon). If still ambiguous, bind the first and list it under "ambiguous" in the report.

## Confidence levels
- **High** — exact value, role-matching scope. Auto-apply after confirmation.
- **Medium** — within tolerance (OKLab ≤ 0.03 ≈ ΔE 3; ±1 px). Show before/after swatch, apply on approval.
- **Low / orphan** — no match. Offer: (a) snap to nearest scale step, (b) create new token, (c) leave. Never decide silently.

## Things scripts must not do
- Bind inside instances' immutable children (override only what is overridable; for nested instance content prefer fixing the main component and say so).
- Touch hidden/locked layers unless asked.
- Bind gradient/image paints (report them).
- Rebind values that are already bound (even to a "wrong" token) — report as "suspicious binding" instead.

## Spacing scale snapping
Detect the scale from existing tokens (4/8-based, T-shirt, etc.). Off-grid values (e.g. 13, 18, 22) → report as "off-scale" with nearest token (12/16, 16/20, 24).

## Typography
If a text node matches a text style by family+size+weight+line-height → `setTextStyleIdAsync(style.id)` (load fonts first). If size matches but line-height differs, report as near-match. Unmatched combos → "orphan type styles" list.

## Effects
Match drop shadows to effect styles by offset/blur/spread/color(+opacity). Bind with `setEffectStyleIdAsync`.

## Report format (dry-run)
```
Scanned 1,248 nodes in 3 frames — 312 unbound properties
Colors   142 → 131 exact, 9 near, 2 orphans
Spacing   96 → 88 exact, 6 off-scale, 2 orphans
Radius    31 → 31 exact
Type      27 → 22 matched to styles, 5 orphan combos
Effects   16 → 16 matched
Top orphans: #6B7280 (text, 12×) → closest text/secondary (#6B7280-ish, ΔE 1.2)
```
After applying, re-run the audit and show the new number.

# REFERENCE: references/dark-mode.md

# Dark mode — professional method

## 1. Detect the architecture
- **Primitive → Semantic** (best): primitives (`gray/50…950`, `blue/500`) hold raw values, semantic (`bg/surface`, `text/primary`) alias them. Add the Dark mode **only to semantic collections** and re-alias.
- **Single flat collection**: compute values directly (script does this).
- **Already has Dark partially**: fill only missing variables; never overwrite existing dark values unless the user says so.

## 2. Re-aliasing (two-layer systems)
Find the primitive the light value aliases (e.g. `gray/50`), then pick its dark counterpart:
- Neutral scales with N steps: mirror — step `i` → step `N+1-i` (50↔950, 100↔900, 200↔800 …), then adjust so that `bg/base` lands on step ~950, `bg/raised` ~900, `bg/overlay` ~850.
- Brand/status scales: light uses 500–600 for fills → dark uses 400–500 (lighter), light text uses 700 → dark text uses 300–400. Tinted backgrounds: light 50–100 → dark 900–950.
- If the needed primitive step does not exist, create it (OKLCH interpolation) and tell the user.

## 3. Rules of thumb
| Role | Light | Dark |
|---|---|---|
| Page background | white / gray-50 | L≈0.18, never pure black |
| Raised surface (card) | white | L≈0.20–0.24 (lighter than page) |
| Overlay / modal | white + shadow | L≈0.26–0.30 |
| Primary text | gray-900 | L≈0.95 (not #FFF) |
| Secondary text | gray-600 | L≈0.72 |
| Border subtle | gray-200 | L≈0.30 |
| Brand fill | 500–600 | 1 step lighter, chroma −10 % |
| Status tinted bg | 50 | L≈0.25, chroma −45 % |
| Shadows | black 8–16 % | black 40–60 % or replaced by border/elevation |
| Focus ring | brand-500 | brand-300/400 |

## 4. Verification (always)
- Text vs surface ≥ 4.5:1 (body), ≥ 3:1 (large ≥ 24px / bold ≥ 18.66px, icons, borders of inputs).
- Check every `text/*` against every `bg/*` it is allowed on, not only the default.
- Check disabled states are still distinguishable.
- Auto-fix by shifting L in 0.01 steps (towards white for text, towards black for surfaces) until pass; log each fix.

## 5. Delivery
1. Dry-run table: variable, light, proposed dark, contrast.
2. Apply on confirmation. Create `Dark` mode with exact same name as in the user's conventions (`Dark`, `dark`, `Night`).
3. Duplicate the selected frame, `setExplicitVariableModeForCollection(collection, darkModeId)` on the copy, screenshot both.
4. List what still looks wrong because of **non-variable** content: raw hex fills (offer Workflow A first), images with white backgrounds, illustrations, logos (suggest alternates), shadows.
5. Suggest also `Dark / High-contrast` if requested.

## Common mistakes to avoid
- Simple RGB inversion (colors shift hue, skin tones/brand break).
- Same saturation as light mode (vibrates on dark).
- Pure `#000` page + pure `#FFF` text (halation).
- Forgetting alpha variables (overlays, hover states: `white/8%` in dark vs `black/6%` in light).
- Re-aliasing primitives instead of semantic tokens (breaks Light).

## Real-file lessons
- Semantic tokens for content **on saturated fills** (`on-colour`, `on-brand`, `on-primary`) and **scrims / alpha / gradient stops** must stay unchanged; auto-darkening turned white into #717171.
- `on-inverse` / `inverse` tokens swap roles in dark (inverse surface becomes light), so review them manually.
- Duplicate variable names from several library versions appear in the audit; dedupe by name before proposing.
- Brand colors used as *text/icon* get a lighter step (e.g. sky-800 → ~sky-400) but as *fills* stay close to the original with lower chroma.
- **Snap-to-primitive mode (library systems).** For aliased semantic tokens compute the ideal dark value, then pick the nearest step *in the same primitive family* (OKLab distance). If the best distance is > 0.04, the scale lacks a suitable step: report "missing primitive: <family> darker tint" instead of forcing a bad match. (Seen in a real system: tinted status surfaces `*/lighter`, `*/dark` all collapsed onto step 1200 with distance 0.2–0.35; and `background/Page` had only pure `base/black`, no near-black #121212.)
- Light text/icon tokens whose light value is already near-white (e.g. `text/action/default`) are content on a colored fill: keep them.
- Names containing `transparent` are alpha tokens: keep.

## Starter (free) plan fallback
Starter allows only **one mode per collection** (`addMode` throws "Limited to 1 modes only"). Detect it (try/catch around `addMode`) and switch to:
1. Create collection `<Name> Dark` (single mode "Dark") with the **same variable names/scopes** and the computed dark values.
2. Clone the frame, walk its fills/strokes and re-bind every variable to the same-named variable in `<Name> Dark` (`setBoundVariableForPaint`, then reassign the paints array).
3. Tell the user that real Light/Dark switching needs a paid plan (multiple modes); the fallback produces a static dark copy of the frame.
Brand/accent **fills** must keep their lightness in dark (white `on-brand` text dropped to 3.1:1 when fills were lightened); only brand text/icons/borders get lighter steps.
Dark-by-nature surfaces (footer, inverse) stay unchanged; so do near-white text tokens (L>0.88) that sit on them.
- Saturated or mid-tone **fills whose names contain `surface`/`bg`** (e.g. `surface/action/primary`, `sale/bg`) are buttons/badges, not tinted backgrounds: keep their lightness. Only light tints (L > 0.75) become dark surfaces. Treating them as tints turned a `#0065fc` button into `#00266e`.

# REFERENCE: references/responsive.md

# Responsive / adaptive — details

## Breakpoints (override with the project's own)
| Name | Width | Columns | Gutter | Margin |
|---|---|---|---|---|
| Desktop | 1440 (1280–1920) | 12 | 24 | 80/120 or max-width 1200 centered |
| Tablet | 768 (744–1024) | 8 | 24 | 32–40 |
| Mobile | 375 (360–430) | 4 | 16 | 16–20 |

Check the file for existing breakpoint frames or layout grid styles first and reuse them.

## Pattern rules
| Desktop pattern | Tablet | Mobile |
|---|---|---|
| Top nav with links | keep, hide secondary links | hamburger + drawer, logo + CTA only |
| Left sidebar | collapsed rail (icons) | off-canvas drawer or bottom tab bar (≤5 items) |
| 3–4 column card grid | 2 columns | 1 column (or horizontal snap carousel) |
| Hero 2-column (text/image) | stacked, image below | stacked, image 16:10 or 4:3 |
| Data table | hide low-priority columns | card list / key-value rows, or horizontal scroll with sticky first column |
| Multi-column footer | 2–3 columns | accordion or single column |
| Modal 600px | 80 % width | full-screen sheet / bottom sheet |
| Inline form rows (2 fields) | keep | stacked, full-width inputs |
| Hover tooltips | tap-to-reveal | inline helper text |
| H1 56–72 | 44–48 | 32–36 |
| Section padding 96–120 | 64–80 | 40–56 |
| Buttons side by side | keep | stacked full-width primary on top |

## Principles
- Content priority: decide what stays, what collapses, what hides; tell the user the decisions.
- Use `FILL` for containers/text blocks, `HUG` for controls, add min/max width on text and cards (`minWidth`, `maxWidth` set on auto-layout children).
- Touch targets ≥ 44×44 (iOS) / 48×48 (Android); body text ≥ 16 px on mobile; line length 45–75 chars.
- Respect safe areas on mobile (status bar 44–59 top, home indicator 34 bottom) if the project designs full-device frames.
- Images: use constraints/`scaleMode: FILL` with fixed aspect ratio; never stretch.
- Keep layer names identical to the source so devs can map breakpoints.

## Variable-mode approach (preferred for design systems)
Create (or reuse) a `Breakpoint` collection with modes `Desktop / Tablet / Mobile`:
- `space/section`, `space/gutter`, `space/stack-lg` …
- `font/display`, `font/h1`, `font/h2` (FLOAT) bound to text styles or fontSize
- `grid/columns`, `radius/card` (optional)
Bind source frames to these variables (Workflow A), then each breakpoint frame only needs
`frame.setExplicitVariableModeForCollection(collection, modeId)` + structural changes (stacking, hiding). Component variants stay single.

## Adaptive vs responsive deliverables
- **Responsive**: one master frame with auto-layout + min/max + wrap; deliver Desktop and show resize behavior frames at min/max widths.
- **Adaptive**: separate frames per breakpoint (default here) named `Page / Desktop`, `Page / Tablet`, `Page / Mobile`, placed side by side in a Section.

## QA checklist (run after each breakpoint)
- No text clipped (`textTruncation`/fixed heights), no node outside parent bounds, no horizontal overflow of frame.
- Every interactive element ≥ 44 px high on mobile.
- Order of reading matches visual order (layer order in auto-layout).
- Screenshot at 1× and confirm; list manual follow-ups (images to re-crop, long copy, nav content decisions).

## Limits (be honest with the user)
Heuristics cannot understand all intent: complex dashboards, canvases, charts, maps and custom illustrations need human review. Always present the change log and ask which patterns to apply when a section is ambiguous.

# REFERENCE: references/extras.md

# Extra capabilities

1. **Accessibility audit** — contrast for every text/background pair (light + dark), min font size, tap targets, missing focus states, color-only meaning. Output pass/fail table + fixes via tokens.
2. **Token health report** — unused variables, duplicates (same value, different names), near-duplicates, variables with ALL_SCOPES, missing descriptions, inconsistent naming (`camelCase` vs `kebab/slash`).
3. **Naming linter & layer cleanup** — rename `Frame 1234`/`Group 5` to meaningful names from role/type, remove empty groups, flatten pointless wrappers, ungroup single-child frames (confirm first).
4. **Spacing/type scale normalizer** — snap off-scale values to the nearest token, propose a scale if none exists.
5. **Component coverage** — % of nodes that are instances of library components vs raw frames; detect detached instances and propose re-linking to the original component.
6. **Multi-theme / brand generator** — create extra modes (Brand B, High-contrast, Compact density, RTL-friendly spacing) from the same semantic layer.
7. **Density modes** — Compact / Comfortable / Spacious modes for spacing and control height variables.
8. **Token documentation frame** — build a visual styleguide in the file (swatches per mode with contrast, type ramp, spacing, radius, elevation) with auto-layout and variable bindings.
9. **Token export** — CSS custom properties (`:root` + `[data-theme="dark"]`), Tailwind config, iOS/Android, Style Dictionary / W3C DTCG JSON.
10. **Before/after diff** — side-by-side screenshots + CSV/markdown change log; save a Figma version before bulk changes and offer rollback info.
11. **Localization stress test** — duplicate frames with longer strings (+40 %), RTL mirroring check, truncation warnings.
12. **State coverage check** — for components: missing hover/focus/disabled/error/loading variants.
13. **Handoff readiness** — verify auto-layout, naming, descriptions, Code Connect mappings, export settings.
14. **Illustration/image dark variants** — flag assets needing alternates in dark mode.
15. **Selection-aware quick commands** — `bind`, `audit`, `dark`, `tablet`, `mobile`, `contrast`, `export css` as short triggers.

# SCRIPT: scripts/audit.js
(Run via use_figma; replace placeholders like ROOT_IDS / COLLECTION_NAME / SOURCE_ID.)

```js
// AUDIT (read-only). Run via use_figma. Replace ROOT_IDS with selected node IDs (string literals).
// Returns grouped unbound values + counts. Never mutates.
const ROOT_IDS = ["REPLACE_ME"];
const roots = [];
for (const id of ROOT_IDS) { const n = await figma.getNodeByIdAsync(id); if (n) roots.push(n); }

const hex = (c) => '#' + [c.r, c.g, c.b].map(v => Math.round(v * 255).toString(16).padStart(2, '0')).join('');
const groups = { color: {}, spacing: {}, radius: {}, strokeWeight: {}, typography: {}, effects: {} };
let scanned = 0, detached = 0;
const add = (g, key, id) => { const e = (g[key] ||= { count: 0, ids: [] }); e.count++; if (e.ids.length < 5) e.ids.push(id); };

function visit(n) {
  scanned++;
  const bv = n.boundVariables || {};
  // Paints
  for (const prop of ['fills', 'strokes']) {
    if (!(prop in n) || n[prop] === figma.mixed) continue;
    const styleId = prop === 'fills' ? n.fillStyleId : n.strokeStyleId;
    if (styleId) continue;
    n[prop].forEach((p, i) => {
      if (p.type !== 'SOLID' || p.visible === false) return;
      const bound = (bv[prop] || [])[i];
      if (bound) return;
      const role = n.type === 'TEXT' ? 'text' : prop === 'strokes' ? 'stroke' : 'fill';
      add(groups.color, `${role}:${hex(p.color)}${p.opacity !== undefined && p.opacity < 1 ? '@' + p.opacity.toFixed(2) : ''}`, n.id);
    });
  }
  // Auto-layout spacing
  if ('layoutMode' in n && n.layoutMode !== 'NONE') {
    for (const k of ['itemSpacing', 'paddingLeft', 'paddingRight', 'paddingTop', 'paddingBottom']) {
      if (!bv[k] && n[k] > 0) add(groups.spacing, `${k.startsWith('padding') ? 'padding' : 'gap'}:${n[k]}`, n.id);
    }
  }
  // Radius / stroke
  if ('cornerRadius' in n && n.cornerRadius !== figma.mixed && n.cornerRadius > 0 && !bv.topLeftRadius && !bv.cornerRadius)
    add(groups.radius, String(n.cornerRadius), n.id);
  if ('strokeWeight' in n && n.strokes && n.strokes.length && n.strokeWeight !== figma.mixed && !bv.strokeWeight)
    add(groups.strokeWeight, String(n.strokeWeight), n.id);
  // Typography
  if (n.type === 'TEXT' && !n.textStyleId) {
    const fs = n.fontSize, fn = n.fontName;
    add(groups.typography, `${fn === figma.mixed ? 'mixed' : fn.family + ' ' + fn.style}/${fs === figma.mixed ? 'mixed' : fs}`, n.id);
  }
  // Effects
  if ('effects' in n && n.effects.length && !n.effectStyleId) add(groups.effects, `${n.effects.length} effect(s)`, n.id);
  // Instances
  if (n.type === 'FRAME' && /^(button|btn|input|card|chip|tag|badge|avatar)/i.test(n.name)) detached++;

  if ('children' in n) for (const c of n.children) visit(c);
}
roots.forEach(visit);

const summarize = (g) => Object.entries(g).sort((a, b) => b[1].count - a[1].count).slice(0, 40)
  .map(([value, v]) => ({ value, count: v.count, sampleIds: v.ids }));
const out = {
  scanned,
  likelyDetachedComponents: detached,
  color: summarize(groups.color), spacing: summarize(groups.spacing), radius: summarize(groups.radius),
  strokeWeight: summarize(groups.strokeWeight), typography: summarize(groups.typography), effects: summarize(groups.effects),
};
out.totalUnbound = ['color', 'spacing', 'radius', 'strokeWeight', 'typography', 'effects']
  .reduce((s, k) => s + Object.values(groups[k]).reduce((a, v) => a + v.count, 0), 0);
return out;
```

# SCRIPT: scripts/bind.js
(Run via use_figma; replace placeholders like ROOT_IDS / COLLECTION_NAME / SOURCE_ID.)

```js
// BIND. Run via use_figma after the user approved the dry-run report.
// DRY_RUN=true only reports what would change. Variables come from local collections;
// for library variables, import them first with figma.variables.importVariableByKeyAsync(key).
const ROOT_IDS = ["REPLACE_ME"];
const DRY_RUN = true;
const COLOR_TOLERANCE = 0.03;   // OKLab distance; 0 = exact only (0.03 is roughly deltaE 3)
const NUMBER_TOLERANCE = 1;
// Never bind device chrome, logos/illustrations or the canvas container itself:
const SKIP_NAMES = /mockup|status bar|statusbar|logo|illustration|wifi|battery|cellular|device/i;
const underSkipped = (n) => { for (let p = n; p; p = p.parent) { if (p.type === 'PAGE') break; if (SKIP_NAMES.test(p.name)) return true; } return false; };

// ---------- color helpers (sRGB -> OKLab) ----------
const lin = (v) => (v <= 0.04045 ? v / 12.92 : Math.pow((v + 0.055) / 1.055, 2.4));
function oklab({ r, g, b }) {
  const [R, G, B] = [lin(r), lin(g), lin(b)];
  const l = Math.cbrt(0.4122214708 * R + 0.5363325363 * G + 0.0514459929 * B);
  const m = Math.cbrt(0.2119034982 * R + 0.6806995451 * G + 0.1073969566 * B);
  const s = Math.cbrt(0.0883024619 * R + 0.2817188376 * G + 0.6299787005 * B);
  return [0.2104542553 * l + 0.793617785 * m - 0.0040720468 * s, 1.9779984951 * l - 2.428592205 * m + 0.4505937099 * s, 0.0259040371 * l + 0.7827717662 * m - 0.808675766 * s];
}
const dist = (a, b) => Math.hypot(a[0] - b[0], a[1] - b[1], a[2] - b[2]);

// ---------- token index (default mode, aliases resolved) ----------
const collections = await figma.variables.getLocalVariableCollectionsAsync();
const colorTokens = [], floatTokens = [];
async function resolve(v, modeId, depth = 0) {
  let val = v.valuesByMode[modeId];
  if (val && typeof val === 'object' && val.type === 'VARIABLE_ALIAS' && depth < 8) {
    const t = await figma.variables.getVariableByIdAsync(val.id);
    const tc = await figma.variables.getVariableCollectionByIdAsync(t.variableCollectionId);
    return resolve(t, tc.defaultModeId, depth + 1);
  }
  return val;
}
for (const c of collections) {
  for (const id of c.variableIds) {
    const v = await figma.variables.getVariableByIdAsync(id);
    const val = await resolve(v, c.defaultModeId);
    // Rank: semantic tokens (not in a collection named primitive/base/palette/core) win ties.
    const semantic = !/primitive|palette|base|core|raw/i.test(c.name);
    if (v.resolvedType === 'COLOR' && val && 'r' in val)
      colorTokens.push({ v, lab: oklab(val), scopes: v.scopes, semantic, name: v.name });
    if (v.resolvedType === 'FLOAT' && typeof val === 'number') floatTokens.push({ v, val, scopes: v.scopes, semantic, name: v.name });
  }
}

function pickColor(rgb, role) {
  const lab = oklab(rgb);
  const want = role === 'text' ? ['TEXT_FILL', 'ALL_SCOPES'] : role === 'stroke' ? ['STROKE_COLOR', 'ALL_SCOPES'] : ['FRAME_FILL', 'SHAPE_FILL', 'ALL_SCOPES'];
  let best = null;
  for (const t of colorTokens) {
    if (!t.scopes.some(s => want.includes(s))) continue;
    const d = dist(lab, t.lab) - (t.semantic ? 0.002 : 0); // tiny bias to semantic
    if (!best || d < best.d) best = { t, d };
  }
  return best && best.d <= COLOR_TOLERANCE ? best : null;
}
function pickFloat(val, scope) {
  let best = null;
  for (const t of floatTokens) {
    if (!t.scopes.includes(scope) && !t.scopes.includes('ALL_SCOPES')) continue;
    const d = Math.abs(t.val - val) - (t.semantic ? 0.01 : 0);
    if (!best || d < best.d) best = { t, d };
  }
  return best && best.d <= NUMBER_TOLERANCE ? best : null;
}

// NOTE: radius is counted per corner; divide by 4 for per-node numbers.
let skippedNodes = 0;
const changes = { color: 0, spacing: 0, radius: 0, strokeWeight: 0 }, mutated = new Set(), orphans = {};
const orphan = (k, key) => { (orphans[k] ||= {}); orphans[k][key] = (orphans[k][key] || 0) + 1; };

function bindPaints(n, prop) {
  if (!(prop in n) || n[prop] === figma.mixed) return;
  if (prop === 'fills' ? n.fillStyleId : n.strokeStyleId) return;
  const role = n.type === 'TEXT' ? 'text' : prop === 'strokes' ? 'stroke' : 'fill';
  const bv = (n.boundVariables && n.boundVariables[prop]) || [];
  const paints = [...n[prop]];
  let touched = false;
  paints.forEach((p, i) => {
    if (p.type !== 'SOLID' || bv[i]) return;
    const m = pickColor(p.color, role);
    if (!m) return orphan('color', role + ':#' + [p.color.r,p.color.g,p.color.b].map(x=>Math.round(x*255).toString(16).padStart(2,'0')).join(''));
    changes.color++; touched = true;
    if (!DRY_RUN) paints[i] = figma.variables.setBoundVariableForPaint(p, 'color', m.t.v); // returns NEW paint
  });
  if (touched && !DRY_RUN) { n[prop] = paints; mutated.add(n.id); }
}
function bindFloat(n, field, scope, bucket) {
  if (!(field in n) || n[field] === figma.mixed || !(n[field] > 0)) return;
  if (n.boundVariables && n.boundVariables[field]) return;
  const m = pickFloat(n[field], scope);
  if (!m) return orphan(bucket, field + ':' + n[field]);
  changes[bucket]++;
  if (!DRY_RUN) { n.setBoundVariable(field, m.t.v); mutated.add(n.id); }
}
function visit(n) {
  if (underSkipped(n)) { skippedNodes++; return; } // skip whole subtree
  bindPaints(n, 'fills'); bindPaints(n, 'strokes');
  if ('layoutMode' in n && n.layoutMode !== 'NONE') {
    bindFloat(n, 'itemSpacing', 'GAP', 'spacing');
    for (const f of ['paddingLeft', 'paddingRight', 'paddingTop', 'paddingBottom']) bindFloat(n, f, 'GAP', 'spacing');
  }
  if ('cornerRadius' in n && n.cornerRadius !== figma.mixed)
    for (const f of ['topLeftRadius', 'topRightRadius', 'bottomLeftRadius', 'bottomRightRadius']) bindFloat(n, f, 'CORNER_RADIUS', 'radius');
  if ('children' in n) n.children.forEach(visit);
}
for (const id of ROOT_IDS) { const r = await figma.getNodeByIdAsync(id); if (r) visit(r); }
return { dryRun: DRY_RUN, wouldBindOrBound: changes, skippedNodes, mutatedCount: mutated.size, mutatedNodeIds: [...mutated].slice(0, 200), orphanValues: orphans };
```

# SCRIPT: scripts/dark-palette.js
(Run via use_figma; replace placeholders like ROOT_IDS / COLLECTION_NAME / SOURCE_ID.)

```js
// DARK MODE generator. Run via use_figma.
// Strategy: SEMANTIC collection (aliases) -> re-alias to a mirrored primitive step.
//           Raw-value collection -> compute OKLCH dark value.
// Set COLLECTION_NAME, DARK_MODE_NAME. DRY_RUN=true returns proposals + contrast report only.
const COLLECTION_NAME = "REPLACE_ME";
const DARK_MODE_NAME = "Dark";
const DRY_RUN = true;
// names that stay identical in both modes: text/icons ON saturated fills (on-colour/on-color/on-brand), scrims, alpha and gradient stops
const KEEP_SAME = /static|on-brand|on-colou?r|constant|scrim|gradient|alpha|transparent|inverse/i;

// ---------- color math ----------
const toLin = (v) => (v <= 0.04045 ? v / 12.92 : Math.pow((v + 0.055) / 1.055, 2.4));
const toSrgb = (v) => { const c = Math.min(1, Math.max(0, v)); return c <= 0.0031308 ? 12.92 * c : 1.055 * Math.pow(c, 1 / 2.4) - 0.055; };
function rgb2oklch({ r, g, b }) {
  const [R, G, B] = [toLin(r), toLin(g), toLin(b)];
  const l = Math.cbrt(0.4122214708 * R + 0.5363325363 * G + 0.0514459929 * B);
  const m = Math.cbrt(0.2119034982 * R + 0.6806995451 * G + 0.1073969566 * B);
  const s = Math.cbrt(0.0883024619 * R + 0.2817188376 * G + 0.6299787005 * B);
  const L = 0.2104542553 * l + 0.793617785 * m - 0.0040720468 * s;
  const a = 1.9779984951 * l - 2.428592205 * m + 0.4505937099 * s;
  const bb = 0.0259040371 * l + 0.7827717662 * m - 0.808675766 * s;
  return { L, C: Math.hypot(a, bb), h: Math.atan2(bb, a) };
}
function oklch2rgb({ L, C, h }) {
  // gamut-map by reducing chroma until in sRGB
  for (let c = C; c >= 0; c -= 0.004) {
    const a = c * Math.cos(h), b = c * Math.sin(h);
    const l = Math.pow(L + 0.3963377774 * a + 0.2158037573 * b, 3);
    const m = Math.pow(L - 0.1055613458 * a - 0.0638541728 * b, 3);
    const s = Math.pow(L - 0.0894841775 * a - 1.291485548 * b, 3);
    const R = 4.0767416621 * l - 3.3077115913 * m + 0.2309699292 * s;
    const G = -1.2684380046 * l + 2.6097574011 * m - 0.3413193965 * s;
    const B = -0.0041960863 * l - 0.7034186147 * m + 1.707614701 * s;
    if ([R, G, B].every(v => v >= -0.0005 && v <= 1.0005)) return { r: toSrgb(R), g: toSrgb(G), b: toSrgb(B) };
  }
  return { r: toSrgb(L), g: toSrgb(L), b: toSrgb(L) };
}
const relLum = ({ r, g, b }) => 0.2126 * toLin(r) + 0.7152 * toLin(g) + 0.0722 * toLin(b);
const contrast = (a, b) => { const [x, y] = [relLum(a), relLum(b)].sort((p, q) => q - p); return (x + 0.05) / (y + 0.05); };

// ---------- role-aware mapping ----------
// Neutral: mirror lightness around the middle with a compressed range (dark surfaces ~0.14-0.28, text ~0.90-0.97).
function darkValue(name, c) {
  const k = rgb2oklch(c), n = name.toLowerCase();
  // very light text/icons are almost always content ON a saturated/dark fill (e.g. text/action/default = white) -> keep
  if (/text|icon|content|foreground|fg/.test(n) && k.L > 0.88) return c;
  // surfaces that are already dark in Light mode (footer, inverse, scrim-like) stay as they are, so their on-colour text keeps its contrast
  if (/bg|background|surface|canvas|container/.test(n) && !/text|icon/.test(n) && k.L < 0.3) return c;
  const neutral = k.C < 0.045; // slate/cool grays count as neutral
  const isText = /text|foreground|fg|content|icon/.test(n);
  const isSurface = /bg|background|surface|canvas|container|fill/.test(n) && !isText;
  const isBorder = /border|stroke|divider|outline/.test(n);
  let L = k.L, C = k.C;
  if (neutral) {
    if (isText) L = Math.min(0.97, Math.max(0.55, 1 - k.L * 0.45 - 0.03)); // dark text -> ~0.95, muted text -> ~0.70
    else if (isBorder) L = 0.27 + 0.35 * (1 - k.L);                           // subtle borders just above surfaces
    else L = Math.min(0.34, 0.18 + 1.5 * (1 - k.L));                          // surfaces: page ~0.18, raised ~0.22+ (lighter than page)
    C = Math.min(C, 0.02);
  } else if (isSurface && k.L > 0.75) { L = 0.22 + 0.18 * (1 - k.L); C *= 0.55; } // light TINTED surfaces only; saturated/mid-tone 'surface/action/primary' fills fall through to the fill rule below          // tinted surfaces (info/success/warn bg)
  else if (isText) { L = Math.min(0.9, 1.05 - k.L * 0.55); C *= 0.8; }           // colored text must brighten
  else if (isBorder) { L = k.L < 0.55 ? Math.min(0.78, k.L + 0.12) : k.L; C *= 0.9; }
  else { C *= 0.9; } // brand/accent FILLS keep their lightness so white on-brand text stays readable (lightening them gave 3.1:1)
  return oklch2rgb({ L, C, h: k.h });
}

// ---------- run ----------
const cols = await figma.variables.getLocalVariableCollectionsAsync();
const col = cols.find(c => c.name === COLLECTION_NAME);
if (!col) return { error: 'Collection not found', available: cols.map(c => c.name) };
const lightModeId = col.defaultModeId;
let dark = col.modes.find(m => m.name === DARK_MODE_NAME);
// NOTE: Figma Starter (free) plan allows only ONE mode per collection -> addMode throws "Limited to 1 modes only".
// In that case use the fallback: a separate collection "<name> Dark" + rebind a cloned frame (see references/dark-mode.md).
if (!dark && !DRY_RUN) dark = { modeId: col.addMode(DARK_MODE_NAME), name: DARK_MODE_NAME };

const rows = [], review = [];
for (const id of col.variableIds) {
  const v = await figma.variables.getVariableByIdAsync(id);
  if (v.resolvedType !== 'COLOR') continue;
  const lv = v.valuesByMode[lightModeId];
  if (lv && lv.type === 'VARIABLE_ALIAS') { review.push({ name: v.name, note: 'alias: re-alias to mirrored primitive step (see references/dark-mode.md)' }); continue; }
  if (KEEP_SAME.test(v.name)) { if (!DRY_RUN && dark) v.setValueForMode(dark.modeId, lv); continue; }
  const dv = darkValue(v.name, lv);
  const alpha = lv.a !== undefined ? lv.a : 1;
  rows.push({ id: v.id, name: v.name, light: lv, dark: dv, alpha });
  if (!DRY_RUN) v.setValueForMode(dark.modeId, { ...dv, a: alpha });
}

// contrast pairs: text/* vs surface/bg/* (adapt names to the system)
const byName = Object.fromEntries(rows.map(r => [r.name, r]));
const pairs = [];
for (const t of rows.filter(r => /text/i.test(r.name)))
  for (const s of rows.filter(r => /(bg|surface|background)/i.test(r.name) && !/text/i.test(r.name)).slice(0, 4)) {
    const ratio = contrast(t.dark, s.dark);
    if (ratio < 4.5) pairs.push({ text: t.name, surface: s.name, ratio: +ratio.toFixed(2) });
  }
const hex = (c) => '#' + [c.r, c.g, c.b].map(x => Math.round(x * 255).toString(16).padStart(2, '0')).join('');
return {
  dryRun: DRY_RUN, collection: col.name, generated: rows.length, needsAliasReview: review.length,
  preview: rows.slice(0, 60).map(r => ({ name: r.name, light: hex(r.light), dark: hex(r.dark) })),
  lowContrastPairs: pairs.slice(0, 30), aliasVariables: review.slice(0, 40),
};
```

# SCRIPT: scripts/responsive.js
(Run via use_figma; replace placeholders like ROOT_IDS / COLLECTION_NAME / SOURCE_ID.)

```js
// RESPONSIVE: clone a desktop frame into Tablet/Mobile and apply layout rules.
// Run via use_figma. Never mutates the source. Call once per breakpoint (page context: same page as source).
const SOURCE_ID = "REPLACE_ME";
const TARGET = { name: "Mobile", width: 375 };      // or { name: "Tablet", width: 768 }
const GUTTER = TARGET.width <= 480 ? 16 : 24;
const MIN_CARD = TARGET.width <= 480 ? 280 : 300;

const src = await figma.getNodeByIdAsync(SOURCE_ID);
const clone = src.clone();
clone.name = `${src.name} / ${TARGET.name}`;
clone.x = src.x + src.width + 120; clone.y = src.y;
const log = [];

// 1) Normalize: absolute groups -> auto layout (infers direction from child geometry)
function inferAutoLayout(n) {
  if (!('children' in n) || n.layoutMode === undefined || n.layoutMode !== 'NONE' || n.children.length < 2) return;
  if (n.type !== 'FRAME') return;
  const kids = [...n.children].filter(c => c.visible);
  const xs = kids.map(c => c.x), ys = kids.map(c => c.y);
  const spreadX = Math.max(...xs) - Math.min(...xs), spreadY = Math.max(...ys) - Math.min(...ys);
  n.layoutMode = spreadY > spreadX ? 'VERTICAL' : 'HORIZONTAL';
  const sorted = kids.sort((a, b) => n.layoutMode === 'VERTICAL' ? a.y - b.y : a.x - b.x);
  const gaps = [];
  for (let i = 1; i < sorted.length; i++) gaps.push(n.layoutMode === 'VERTICAL' ? sorted[i].y - (sorted[i - 1].y + sorted[i - 1].height) : sorted[i].x - (sorted[i - 1].x + sorted[i - 1].width));
  n.itemSpacing = Math.max(0, Math.round(gaps.sort((a, b) => a - b)[Math.floor(gaps.length / 2)] || 0));
  log.push({ id: n.id, change: 'auto-layout inferred ' + n.layoutMode });
}

// 2) Responsive rules
function adapt(n, depth = 0) {
  if (!('children' in n)) return;
  [...n.children].forEach(c => adapt(c, depth + 1));
  if (n.type !== 'FRAME' && n.type !== 'COMPONENT' && n.type !== 'INSTANCE') return;
  if (n.layoutMode === 'NONE') inferAutoLayout(n);
  if (n.layoutMode === 'NONE') return;

  const nm = n.name.toLowerCase();
  const kids = n.children.filter(c => c.visible);
  // rows that contain a small control/icon (e.g. FAQ item: label + '+') are inline rows, never stack them
  const inlineRow = kids.some(c => Math.max(c.width, c.height) <= 48 && !('children' in c && c.children.length > 1));
  // horizontal row of >=2 sibling blocks that would overflow -> stack or wrap
  if (n.layoutMode === 'HORIZONTAL' && kids.length >= 2 && !inlineRow && !/nav|header|tabs|chip|tag|button|icon|avatar|breadcrumb|toolbar/.test(nm)) {
    // FILL children shrink inside the clone, so measure real content: fixed children keep their width, FILL ones count as MIN_CARD.
    const need = kids.reduce((s, c) => s + (c.layoutSizingHorizontal === 'FILL' || c.layoutGrow ? MIN_CARD : Math.min(c.width, 600)), 0) + n.itemSpacing * (kids.length - 1) + n.paddingLeft + n.paddingRight;
    if (need > TARGET.width - GUTTER * 2) {
      const cardLike = kids.length >= 3 && kids.every(c => c.type === 'FRAME' || c.type === 'INSTANCE');
      if (cardLike && TARGET.width > 480) {
        const isSection = n.parent === clone; // top-level section: owns the page gutters
        if (isSection) n.paddingLeft = n.paddingRight = Math.min(n.paddingLeft, GUTTER);
        const outer = isSection ? 0 : GUTTER * 2; // nested rows sit inside a section whose gutters are applied later (post-order traversal)
        const colW = Math.floor((TARGET.width - outer - n.paddingLeft - n.paddingRight - n.itemSpacing) / 2);
        n.layoutWrap = 'WRAP'; n.counterAxisSpacing = n.itemSpacing; // row gap, otherwise wrapped rows touch
        kids.forEach(c => { c.layoutGrow = 0; c.layoutSizingHorizontal = 'FIXED'; c.resize(colW, c.height); if ('layoutMode' in c && c.layoutMode !== 'NONE') c.layoutSizingVertical = 'HUG'; });
        n.layoutSizingVertical = 'HUG';
        log.push({ id: n.id, change: 'wrap 2-col' });
      }
      else {
        n.layoutMode = 'VERTICAL'; n.layoutWrap = 'NO_WRAP';
        // layoutGrow was the main-axis "fill" of the old row; in a column it would stretch HEIGHT, so reset it first.
        kids.forEach(c => { c.layoutGrow = 0; c.layoutSizingHorizontal = 'FILL'; if (c.type === 'TEXT' || ('layoutMode' in c && c.layoutMode !== 'NONE')) c.layoutSizingVertical = 'HUG'; }); // rectangles/images keep their height
        n.layoutSizingVertical = 'HUG';
        log.push({ id: n.id, change: 'row -> column' });
      }
    }
  }
  // nav: hide link list on small screens (needs hamburger menu component from the DS)
  if (/nav|header/.test(nm) && n.layoutMode === 'HORIZONTAL' && TARGET.width <= 768) {
    n.children.filter(c => /links|menu/i.test(c.name)).forEach(c => { c.visible = false; log.push({ id: c.id, change: 'nav links hidden -> add hamburger' }); });
    n.children.forEach(c => { if (c.layoutGrow) c.layoutGrow = 0; });
    n.primaryAxisAlignItems = 'SPACE_BETWEEN';
    n.paddingLeft = n.paddingRight = GUTTER;
  }
  // sections: gutters + fill
  if (depth <= 2 && n.layoutMode === 'VERTICAL') {
    n.paddingLeft = Math.min(n.paddingLeft, GUTTER); n.paddingRight = Math.min(n.paddingRight, GUTTER);
    if (n.paddingTop > 64) n.paddingTop = TARGET.width <= 480 ? 40 : 56;
    if (n.paddingBottom > 64) n.paddingBottom = TARGET.width <= 480 ? 40 : 56;
  }
  // wide fixed children inside auto-layout -> FILL
  if (n.parent && 'layoutMode' in n.parent && n.parent.layoutMode !== 'NONE' && n.width > TARGET.width - GUTTER * 2) {
    try { n.layoutSizingHorizontal = 'FILL'; } catch (e) { /* not allowed in this context */ }
  }
}
clone.resize(TARGET.width, clone.height);
if (clone.layoutMode === 'NONE') inferAutoLayout(clone);
if (clone.layoutMode !== 'NONE') { clone.layoutSizingVertical = 'HUG'; }
adapt(clone);

// 3) Typography scale-down for large headings (only when text has no style/variable binding; styled text should use a Breakpoint variable mode instead)
// wrap long single-line text that would overflow
for (const t of clone.findAllWithCriteria({ types: ['TEXT'] })) {
  if (t.width > TARGET.width - GUTTER * 2 && t.parent && 'layoutMode' in t.parent && t.parent.layoutMode !== 'NONE') { t.layoutSizingHorizontal = 'FILL'; t.textAutoResize = 'HEIGHT'; }
}
const scale = TARGET.width <= 480 ? 0.7 : 0.85;
for (const t of clone.findAllWithCriteria({ types: ['TEXT'] })) {
  if (t.fontSize !== figma.mixed && t.fontSize >= 32 && !(t.boundVariables && t.boundVariables.fontSize) && !t.textStyleId) {
    const fonts = t.getStyledTextSegments(['fontName']).map(s => s.fontName);
    for (const f of fonts) await figma.loadFontAsync(f);
    t.fontSize = Math.max(24, Math.round(t.fontSize * scale));
    if (t.textAutoResize === 'WIDTH_AND_HEIGHT' && t.width > TARGET.width - GUTTER * 2) { t.textAutoResize = 'HEIGHT'; }
    log.push({ id: t.id, change: 'font scaled' });
  }
}
// 4) Tap-target check
const smallTargets = clone.query('[name*=utton], [name*=nput], [name*=Toggle]').toArray().filter(n => n.height < 44 && TARGET.width <= 480).map(n => n.id).slice(0, 20);

figma.viewport.scrollAndZoomIntoView([clone]);
return { cloneId: clone.id, size: [clone.width, clone.height], changes: log.slice(0, 80), changeCount: log.length, tapTargetsUnder44: smallTargets };
```