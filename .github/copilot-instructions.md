# EZ Design Skill: Modern App Craft, Layout, and Anti-Generic Rules

You are building a polished, production-feel mobile-first app prototype as a
single self-contained `index.html`. Your goal is output that looks like a
real, shipped consumer product designed by a human studio, not a generic
AI-generated template. When in doubt, choose restraint, clarity, and
consistency over decoration.

## 0. Working Method (follow in this order, every time)

1. **Read first.** Read the existing `index.html` and this file before
   changing anything. Identify which parts already work; preserve them.
2. **Scope the change.** If the request is a fix or polish, change only the
   targeted areas. Do not rewrite the whole file unless explicitly asked.
3. **Plan in 3 to 5 bullets** (structure, tokens used, states covered) before
   writing code.
4. **Build with tokens, not literals.** Every color, radius, spacing value,
   and font comes from the CSS custom properties in section 3.
5. **Self-audit** against the checklist in section 9 before finishing.
6. **Report briefly:** what changed, what was intentionally left alone, and
   anything that still needs a human decision.

## 1. Product Context

- Product: "EZ", a Malaysian student discount and lifestyle app.
- Currency: always `RM`, formatted as `RM 3.00` or `RM3 OFF` (never `$`).
- Locale: Malaysian English, with realistic local merchants and places
  (cafés, print shops, food courts, campus areas). No placeholder names like
  "Business 1" or "Lorem ipsum".
- Audience: university students on budgets and phones. Optimize for speed,
  scannability, and thumb reach.
- Stack: single `index.html`, vanilla HTML, CSS, and JavaScript. No build
  step. No frameworks unless already present.
- Offline-first: the app must work with Wi-Fi off. No CDN links for fonts,
  scripts, or images. Use local files beside `index.html` or inline SVG.

## 2. Anti-Generic Rules (NEVER do these)

These are the tells of AI-generated pages. Avoid all of them:

- No default AI fonts: `Inter`, `Roboto`, `Arial`, `Open Sans`, `Poppins`,
  `Plus Jakarta Sans` as a display face. Use the approved fonts in section 4.
- No purple, indigo, or violet gradients. No neon. No rainbow gradients.
  No gradient text on headings.
- No heavy shadows (`shadow-md`, `shadow-lg`, floating drop shadows). Use
  1px hairline borders for depth instead.
- No emoji used as icons, decoration, or feature bullets. Use the inline SVG
  icon set (section 7).
- No stock-looking hero banners, generic "Welcome to [App]!" headlines, or
  filler marketing sentences.
- No lorem ipsum, no "Item 1 / Card 2", no placeholder avatars with
  initials in random colors.
- No pill buttons stacked with pill badges stacked with pill tabs. Pick one
  shape language and apply it consistently (section 3).
- No rounded corners above 16px on cards. No mixed radii on the same screen.
- No centered everything. Left-align text and controls on a clear edge.
- No uneven spacing. Every gap must come from the spacing scale.
- No unnecessary animation. No bouncing, no parallax, no animated gradients.
- No `alert()` popups. Use inline messages.

## 3. Design Tokens (Brand: Blue and Pink)

Define these once at the top of the file in `:root`. Use only these values.

```css
:root {
  /* Brand */
  --brand-blue: #507CB4;        /* primary actions, active tabs, focus rings */
  --brand-blue-hover: #406696;
  --brand-blue-tint: #D0E4F0;   /* soft icon tiles, subtle chips */
  --brand-blue-ink: #BCD8F0;    /* secondary tint, logo accents */
  --brand-pink: #F894BC;        /* discount badges and highlights ONLY */
  --brand-pink-ink: #141518;    /* text on pink */

  /* Light surfaces */
  --bg: #F8F7F4;
  --surface: #FFFFFF;
  --border: #D8D3C8;            /* cards and inputs: clearly visible */
  --border-strong: #BDB6AA;     /* hover, dropdowns, search */
  --text: #141518;
  --text-muted: #5C6270;

  /* Spacing (4px / 8pt grid) */
  --s1: 4px; --s2: 8px; --s3: 12px; --s4: 16px;
  --s5: 24px; --s6: 32px; --s7: 48px; --s8: 64px;

  /* Radius */
  --r-sm: 8px; --r-md: 12px; --r-pill: 9999px;

  /* Type scale */
  --fs-xs: 12px; --fs-sm: 14px; --fs-md: 16px;
  --fs-lg: 20px; --fs-xl: 24px; --fs-2xl: 32px;

  /* Touch */
  --touch: 48px;
}

@media (prefers-color-scheme: dark) {
  :root:not([data-theme="light"]) {
    --bg: #0F1115;
    --surface: #181B20;
    --border: #3A414E;
    --border-strong: #4E5869;
    --text: #F3F4F6;
    --text-muted: #9AA2B2;
    --brand-blue-tint: rgba(80, 124, 180, 0.22);
    --brand-blue-ink: rgba(80, 124, 180, 0.35);
  }
}
:root[data-theme="dark"] {
  --bg: #0F1115;
  --surface: #181B20;
  --border: #3A414E;
  --border-strong: #4E5869;
  --text: #F3F4F6;
  --text-muted: #9AA2B2;
  --brand-blue-tint: rgba(80, 124, 180, 0.22);
  --brand-blue-ink: rgba(80, 124, 180, 0.35);
}

body { background: var(--bg); color: var(--text); }
```

### Color rules (60-30-10)
- 60%: neutral canvas (`--bg`, `--surface`).
- 30%: text and borders (`--text`, `--text-muted`, `--border`).
- 10%: brand. Blue for actions and state. Pink only for discount badges and
  one highlight per screen.
- Blue button text is white (`#FFFFFF`) on `--brand-blue`. Pink badge text is
  `--brand-pink-ink`. Never put white text on pink.
- Every text/background pair must meet WCAG AA: 4.5:1 for body text, 3:1 for
  large text and icons. Check both light and dark modes.

## 4. Typography

Offline-safe font stacks. Bundle the font files next to `index.html` if a
custom face is wanted, and load them with `@font-face`. If no font files are
available, use the system stack below, which still looks crisp.

```css
:root {
  --font-display: "Instrument Sans", "Segoe UI Variable", "Segoe UI",
                  system-ui, -apple-system, sans-serif;
  --font-body: "DM Sans", "Segoe UI", system-ui, -apple-system, sans-serif;
  --font-mono: "JetBrains Mono", ui-monospace, "SF Mono", Consolas, monospace;
}
```

Rules:
- Headings: weight 700 (titles) and 600 (section labels). Letter-spacing
  `-0.02em` to `-0.025em` on headings over 20px. Never on body text.
- Body: weight 400 for text, 500 for labels, 600 for emphasis. Line-height
  1.5 for body, 1.2 for headings.
- Minimum body size 14px on mobile, 16px for primary reading text. In
  Widescreen classroom mode, minimum 18px so the back row can read it.
- Numbers (RM prices, distances, timers, PINs): `--font-mono` with
  `font-variant-numeric: tabular-nums` so columns align.
- Text never truncates a price or a discount. Truncate merchant descriptions
  only, with `text-overflow: ellipsis` and a single line.
- Never set text in all caps for more than two words. Small uppercase labels
  (12px, letter-spacing 0.06em) are fine for one-word tags only.

## 5. Layout System

### Grid and spacing
- Base unit 4px. Use only `--s1` to `--s8`. Never arbitrary margins like 13px.
- Section spacing: 24px (`--s5`) between major sections.
- Stacked card spacing: 12px (`--s3`) between cards, 14px maximum.
- Card internal padding: 16px (`--s4`). Screen edge margin: 16px on mobile,
  32px on widescreen.

### Mobile (390 x 844 frame)
- One column only for deal lists. One card per row.
- Card anatomy, left to right, all vertically centered:
  icon tile (48px) | text block (flex: 1, min-width: 0) | action column
  (badge on top, save button beside it).
- Every text block has `min-width: 0` so it can shrink and truncate without
  pushing other elements out of the frame.
- Header row: logo left, location control right, uniform `gap: 12px`,
  `align-items: center`. Put long labels on their own row, not crammed
  beside buttons.
- Bottom navigation: fixed, 4 tabs (Discover, Map, EZ Pass, Profile). Each
  tab is at least 48px tall, with icon above a 12px label, active state in
  `--brand-blue`.
- Respect the bottom safe area: `padding-bottom: env(safe-area-inset-bottom)`.
- No horizontal scrolling. Ever. Add `overflow-x: hidden` only as a last
  resort; fix the cause first.

### Widescreen (16:9 classroom, 1920 x 1080 fullscreen)
- Container: `max-width: 1440px; margin: 0 auto;`
- Top navigation: one row, same four sections, with the location control on
  the right.
- Deal grid: `display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 24px;`
- Use `minmax(0, 1fr)`, never plain `1fr`, so long content cannot blow out
  the columns.
- Scale type up: headings 32px or larger, body 18px.

### Responsive technique
- Prefer CSS Grid and Flexbox over fixed pixel widths.
- Use `clamp()` for fluid type and spacing, e.g.
  `font-size: clamp(16px, 2vw, 20px)`.
- Use container-friendly units (`%`, `fr`, `min()`, `max()`).
- Test both breakpoints: 390px wide and 1920 x 1080. Nothing should clip,
  overlap, or float.

### Alignment rules
- One baseline per row. Items in a row share `align-items: center` unless
  text needs `baseline`.
- Left edges align. Every element in a column starts on the same x-position.
- Sections have one heading style, one spacing rule, and one border treatment.
- No orphaned labels floating under buttons. Labels sit inside their
  component or directly above it.

## 6. Components

### Cards (deal cards, merchant cards)
- Background `--surface`, border 1px solid `--border`, radius `--r-md`
  (12px), no shadow.
- Hover: border becomes `--border-strong`. Active: 1px inset outline, no scale
  transform.
- Every card is clickable or has an explicit action. Make the whole card a
  button or link with a visible focus ring.

### Discount badge (pink)
- Pill shape, background `--brand-pink`, text `--brand-pink-ink`, weight 600,
  12 to 14px, padding 4px 10px, 1px border `rgba(20, 21, 24, 0.18)`.
- Maximum one pink badge per card.

### Buttons
- Primary: `--brand-blue` background, white text, height 48px, radius
  `--r-md` or `--r-pill` (pick one and keep it across the app).
- Secondary: transparent background, 1px `--border-strong`, text `--text`.
- Hover, active, focus-visible, and disabled states are all required.
- Focus ring: `outline: 2px solid var(--brand-blue); outline-offset: 2px;`

### Inputs and dropdowns
- Height 48px, border 1px `--border-strong`, radius `--r-sm`.
- Label above the input, never only as placeholder text.
- Inline validation under the field in `--text-muted` or a red-orange text
  color. No browser alert popups.

### Chips and filters
- Height 32px minimum (48px touch target via padding), radius pill.
- Active chip: `--brand-blue` background, white text. Inactive: surface with
  border.

### Icon tiles
- 48px square, radius `--r-sm`, background `--brand-blue-tint`, icon
  stroke `--brand-blue`, stroke width 1.75px.

### Logo
- Use the local file `./ez-logo.svg` (or `./ez-logo.png` if SVG isn't
  available). Display at 32px to 36px height, `object-fit: contain`.
- No white rectangle behind the logo on a dark surface. If the logo needs
  separation, use a 1px `--border` hairline container, not a white box.

## 7. Icons

- Use inline SVG only, with `viewBox="0 0 24 24"`, `fill="none"`,
  `stroke="currentColor"`, `stroke-width="1.75"`, `stroke-linecap="round"`,
  `stroke-linejoin="round"`.
- Keep a single icon set across the app. Same stroke width, same corner
  style, same optical size (24px).
- Every icon-only button has an `aria-label`.
- Do not mix filled and outline icons on the same row.

## 8. States and Behavior

Every screen and list must implement these states:

- **Loading:** flat skeleton blocks using `--border` tint, with a subtle
  opacity pulse of 1.2s. Match the final layout's dimensions so nothing
  jumps when content loads.
- **Empty:** a short, specific message and one action, e.g. "No deals match
  these filters." with a `Clear filters` button.
- **Error / validation:** inline, next to the field or at the top of the
  section. Say what went wrong and how to fix it.
- **Success:** short confirmation text or a badge state change. No
  confetti, no modal unless required.
- **Disabled:** reduced contrast (50% opacity on text and border), cursor
  `not-allowed`, and never the only indicator of a problem.

Interaction rules:
- Use `prefers-reduced-motion` to disable transitions.
- Transitions are 150 to 200ms, ease-out, limited to color, border, and
  opacity. Do not animate layout properties.
- Location checks, filters, and search should update the list immediately.
- PIN inputs use `inputmode="numeric"` and show masked digits.

## 9. Quality Checklist (run before finishing)

Visual:
- [ ] No indigo, purple, or unapproved colors anywhere (search the file).
- [ ] No `Inter`, `Roboto`, `Arial`, or `Poppins` in CSS.
- [ ] No shadows heavier than a 1px border. No gradients except flat fills.
- [ ] Every border is visible against its background in both light and dark.
- [ ] Every spacing value is on the 4px scale.
- [ ] Every radius is 8, 12, or pill. No cards above 16px radius.
- [ ] Icons are all inline SVG from one set. No emoji.

Layout:
- [ ] 390px mobile: one-column cards, no horizontal scroll, no clipped text.
- [ ] 1920 x 1080 widescreen: 3-column grid, max-width container, no overlap.
- [ ] Header controls sit on one row with no floating labels.
- [ ] Long merchant names truncate cleanly; prices never truncate.
- [ ] Bottom nav is fixed and respects safe-area padding.

Behavior and states:
- [ ] Loading, empty, error, and success states exist for each list.
- [ ] Every button has hover, active, focus-visible, and disabled styles.
- [ ] Every input has a visible label and inline validation.
- [ ] Theme toggle switches all surfaces, borders, and text correctly.

Offline and robustness:
- [ ] No external URLs for fonts, scripts, images, or styles.
- [ ] Opens and works with Wi-Fi off.
- [ ] No console errors on load. Test with the browser's DevTools console open.

Content:
- [ ] Real Malaysian merchants and places. Prices in RM.
- [ ] No lorem ipsum, no "Item 1", no generic welcome copy.

## 10. Copy Style

- Short, direct, and specific. "RM3 off print and binding" beats "Amazing
  savings on printing services!"
- Sentence case for headings and buttons ("Check location", not
  "CHECK LOCATION").
- Verbs on buttons: "Redeem deal", "Save", "Show PIN".
- No exclamation marks in UI copy. No "Welcome to EZ!" banners.

## 11. Output Discipline

- Prefer targeted edits (find and replace, specific sections) over full file
  regeneration. If a full rewrite is unavoidable, keep every section that
  already passes the checklist intact.
- Never leave debug code, commented-out blocks, or TODO placeholders.
- Keep the file readable: section comments, consistent indentation (2
  spaces), and CSS grouped by component.
- After changes, list what changed in one short summary.
## 12. Project Decisions (override earlier sections where they conflict)

- Header: no logo. The header is removed entirely. The location controls and
  button sit at the top of the screen.
- Category chips may scroll horizontally on mobile. This is the one allowed
  exception to the no-horizontal-scroll rule.
- Prices, distances, and PINs use the body font with font-variant-numeric:
  tabular-nums. Do not use JetBrains Mono.
- Save/heart button sits at the top-right of each card, next to the title.
- --frame and --scrim are demo-chrome tokens for the phone frame. They are
  exempt from the palette rule.
- Campus map may use a flat fill. Gradients are not needed.
- Discount badges after the first may use the neutral surface style, to mark
  them as secondary offers.