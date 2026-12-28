# EZ Prototype — Design System & Engineering Brief

## 1. Product & Non-Negotiables
- **Product:** "EZ", a Malaysian student discount and lifestyle app. Currency is `RM`.
- **Stack:** Single file `index.html`, vanilla JavaScript, styling in an inline `<style>` block (or a local stylesheet). No runtime Tailwind CDN, no external images or fonts that fail offline.
- **Offline:** Bespoke inline SVG icons and marks. A self-contained SVG/canvas QR generator. The app must run with zero network.
- **EZ PITCH DEMO bar (always visible):** `[ Mobile | Widescreen ]`, `[ Student | Merchant ]`, `[ Light | Dark ]`, and a `Replay Launch` button.

## 2. Anti-Slop Rules (never use)
- Fonts `Inter`, `Roboto`, `Arial`.
- Purple/indigo gradients, electric-lime neon, glowing glassmorphism blobs.
- `shadow-md`, `shadow-lg`, or floating card shadows. Use flat surface contrast and `1px` hairline borders.
- Emoji-stuffed cards, overlapping pills on icons, "Lorem ipsum" or "John Doe" text.

## 3. Design Tokens (60-30-10)
- **Typography**
  - Headings: `Plus Jakarta Sans` (600–800, letter-spacing `-0.03em`).
  - UI copy: `Manrope` (400–600).
  - Prices, distances, PINs, timers: `JetBrains Mono` with `font-variant-numeric: tabular-nums`.
- **Light (default):** canvas `#F8F7F4`, surface `#FFFFFF`, hairline `#E6E3DC`, ink `#141518`, muted ink `#5C6270`.
- **Dark:** canvas `#0F1115`, surface `#181B20`, hairline `#2A2F38`, ink `#F3F4F6`, muted ink `#9AA2B2`.
- **Accent `#E04F16` (burnt orange):** primary actions, active navigation, key discount badges, verified cues only.
- **Spacing:** 4px grid (`4, 8, 12, 16, 24, 32, 48, 64`).
- **Radius:** `12px` for cards and containers; `9999px` for primary buttons, category filters, and discount badges.
- **Brand Logo:** Always use the local image file `./ez-logo.png` (`<img src="./ez-logo.png" alt="EZ App Logo">`) for the app icon, splash launch screen, header mark, and browser favicon. Do NOT replace it with a generic SVG, text box, or emoji.

## 4. Real-World Calibration (verified examples; principles only, never copy logos, icons, or layouts)
- **Touch 'n Go eWallet (Malaysia), homepage redesign rolled out 4 June 2026:** most-used services moved to the front screen so users don't dig through menus. The bottom navigation was reordered around the most-used features and designed for one-handed use.
  - *Apply:* Put the three most-used actions (Search, Campus Location, EZ Pass) above the fold. Keep the tab bar within thumb reach.
- **Grab (Malaysia):** one app switches between ride-hailing, food, packages, and groceries.
  - *Apply:* The Student / Merchant switch keeps the same shell and changes only the content.
- **Material 3 / Android accessibility guidance:** touch targets at least 48×48dp with 8dp between them; spacing in 4dp increments; 16dp margins on compact screens, 24dp on medium and expanded.
  - *Apply:* Every button, tab, and interactive row is at least 48px, with 8px gaps.
- **Apple Human Interface Guidelines, tab bars:** keep the tab bar visible on every top-level screen. Icons are 25×25pt in regular layouts and 18×18pt in compact ones.
  - *Apply:* Four-tab bar with a consistent line-icon set drawn as inline SVG.
- **Modern patterns (2026 design roundups; principles only):**
  - Headspace: one primary task per onboarding screen.
  - Notion: a few setup questions, then build the workspace.
  - Monarch Money and Robinhood: finance clarity for anxious users, with plain amounts and explicit fees.
  - Duolingo and Strava: one focal progress metric.
  - Apple Health: accessibility and dark-mode care.
  - *Apply:* EZ Pass shows one large RM savings figure. Redemption is one question per step.

## 5. Responsive Layout
- **Mobile (`390 × 844` phone frame):**
  - Launch: a matte home-screen overlay with the `EZ` icon. Tapping it plays a ~1.2s logo splash, then fades into Discover.
  - Deal cards: one per row. Layout is a muted square SVG icon (left), merchant name and one-line deal summary with distance (middle), and a burnt-orange discount pill plus a save button (right). No clipped or wrapped merchant names.
  - Bottom nav: fixed four tabs, `Discover`, `Map`, `EZ Pass`, `Profile`.
- **Widescreen (`16:9` classroom screen, `1920 × 1080`):**
  - Container `max-w-[1440px]`, balanced outer padding.
  - Single-row top navigation with the same four tabs.
  - Three-column deal grid. Body and titles at least `18px`.

## 6. Content, Flows & Required States
- **Catalog (12+ Malaysian deals):**
  - Fast food: McDonald's, Burger King.
  - Local food: Nasi Lemak Kampung, Kopitiam & Roti Canai, BananaBro.
  - Cafés and drinks: Artisan Café, Matcha Lounge, Boba / Fruit Tea, Boost Juice.
  - Stationery and print: Campus Stationery & Art Supply, Print & Binding Hub, Bookstore.
  - Label the data with a subtle "Sample pitch data" tag.
- **Location checker:** Campus Hub selector and a `Check Location` button. Use `navigator.geolocation`, with instant preset fallback (`Main Gate`, `Library`, `Food Street`) so demos never stall. Distances recalculate and sort.
- **Deal detail and redemption:** Bottom sheet with hours, terms, and a sticky `Redeem Deal` button. It generates a QR code, a 4-digit PIN, and a ticking `05:00` countdown.
- **Merchant view:** Weekly student redemptions, peak hours, active-deal toggles, and a working mock PIN verifier.
- **Required states:**
  - **Loading:** flat hairline skeleton shimmer when switching campus or location.
  - **Empty:** card with a helpful message and a `Clear Filters` button when search returns nothing.
  - **Validation:** inline errors for invalid or empty Merchant PINs. No `alert()`.

## 7. Build Order & Definition of Done
1. Check light and dark contrast on every card, input, modal, and nav bar. Body text must meet 4.5:1.
2. Check for zero horizontal overflow and zero clipped text at `390px` and `1440px`.
3. Check offline behaviour: icons, QR code, countdown, location fallback, and launch replay all work with the network off.
4. Every button has hover, active, and focus states using the `#E04F16` accent rule.
