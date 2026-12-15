# CricIQ: UI / UX Specification (v2, aligned to your reference)
 
> **Reference analysed:** the uploaded video of the "Rallyo Club" sports-facility website (tennis/fitness). I extracted frames and sampled colours from them. This version replaces the earlier generic spec. The *style language* is taken from the reference; the *content and data screens* are cricket-specific.
> What I could **not** see: exact fonts, easing curves and timings (a screen recording hides these). Those values are my best-match recommendations and are marked "recommended".
 
---
 
## 1. What the Reference Does (Breakdown)
 
| Observation from the video | Design meaning |
|---|---|
| Whole site sits on a **soft warm-grey canvas**; sections are **big rounded cards** floating on it | Layered, calm, premium; content is grouped into "tiles" |
| **Full-bleed action photography** inside a huge rounded hero card, headline overlaid bottom-left in white | Emotion first; text sits on the image, not beside it |
| **Black pill buttons** with a small **circular arrow icon** ("Join our course ->", "Get in touch ->") | One unmistakable action style; arrow signals forward motion |
| **Outlined micro-tags** ("Outdoor area", "Sports center", "Facilities", "Popular", "Best Seller") | Light categorisation without clutter |
| **Circular prev / next arrows** (one outlined, one filled black) under every carousel | Horizontal browsing is everywhere; same control each time |
| **Terracotta (clay-court orange) and forest green** colour-blocked cards, with **sage and sky-blue** photo tones | A restrained earthy palette taken from the sport itself |
| **Highlighted words in a green pill** inside headlines ("specialized", "performance", "Sports Facilities") | Emphasis through a filled highlight, not italics or bold alone |
| Large, tight, **bold neo-grotesque headlines** (black on grey) with small grey supporting text | Strong hierarchy through size contrast |
| **Pricing cards**: terracotta and photo-backed, black price pill, circular white arrow button | Cards double as photography and action |
| **Frosted-glass labels** on photos (facility titles, coach names) | Text stays legible over any image |
| **Floating mini-cards** ("Download Our App", "Refer a friend" in black with avatars) | Small utility cards overlapping bigger ones for depth |
| **Team strip** with portrait cards and a terracotta "Join our community" card in the row | Break the pattern with one colour card |
| **Footer as a white rounded card** with link columns, newsletter input and a green-highlighted tagline | The page ends on the same card language |
| A floating **black circular logo badge** that sticks while scrolling | Persistent brand anchor, replaces a heavy navbar |
| Content moves as one **continuous smooth scroll**; sections slide over each other | The "smoothness" you want |
 
*(The pink progress bar and pause button at the bottom of the video are the video player, not part of the design.)*
 
---
 
## 2. Design Principles for CricIQ
 
1. **Cards on a canvas.** Every block is a rounded card on a warm-grey background.
2. **Photography and colour blocks first, charts second.** Landing and marketing areas lead with big cricket imagery; data screens switch to clean white cards but keep the same shapes, pills and arrows.
3. **One primary action style:** the black pill with a circular arrow.
4. **Earth tones from the game itself:** clay-pitch terracotta, outfield green, sage, sky. No neon, no gradients as decoration.
5. **Emphasis by highlight:** key words in headlines get a green pill background.
6. **Smooth by default:** continuous scroll, eased transitions, no abrupt jumps. Motion explains hierarchy.
7. **Phone first, scales up gracefully** (see section 10).
 
---
 
## 3. Colour System
 
Sampled from the video (page background `#F2F2F2`, terracotta `#B56743`, sage `#9FA98A`, white `#FDFDFD`); the rest are matched by eye and recommended.
 
### 3.1 Core palette (Light, default)
 
| Token | Hex | Where used |
|---|---|---|
| `--canvas` | `#F2F2F2` | Page background |
| `--card` | `#FDFDFD` | Standard cards, footer card, data cards |
| `--ink` | `#0A0A0A` | Headlines, black pill buttons, black info cards |
| `--ink-2` | `#6C6867` | Body copy, captions (checked for contrast on `--canvas`: use at 16 px+; for 12-14 px use `#585451`) |
| `--line` | `#DFDFE1` | Borders, dividers, outlined tags |
| `--clay` (primary accent) | `#B56743` | Hero colour-blocks, "Popular" cards, key CTA cards, Team A in charts |
| `--clay-deep` | `#8F4D2E` | Hover/pressed on clay, text on light backgrounds |
| `--outfield` (secondary accent) | `#3F7A5C` | Highlight pills in headlines, win states, Team B in charts |
| `--outfield-deep` | `#2F5D46` | Hover, text on light |
| `--sage` | `#9FA98A` | Soft photo tint, subtle section fills |
| `--sky` | `#9AAEC8` | Info states, sky-photo tint |
| `--ball-red` | `#C8412B` | Wickets, errors (distinct from clay: use a more saturated red and an icon) |
| `--amber` | `#B7791F` | Turning points, "Estimated" tags |
 
### 3.2 Dark theme (optional, "Night Match")
 
| Token | Hex |
|---|---|
| `--canvas` | `#0E0F0E` |
| `--card` | `#181A18` |
| `--ink` (text) | `#F2F2F2` |
| `--ink-2` | `#A3A8A2` |
| `--line` | `#2A2D2A` |
| `--clay` | `#D0805B` |
| `--outfield` | `#58B07F` |
| Pill buttons invert: white pill, black arrow | |
 
### 3.3 Colour rules
- Colour-blocking: one large clay card and one large green/photo card side by side (as in the pricing and "Discover Excellence" sections); never more than **two** saturated blocks in view.
- On photos: a bottom dark gradient (`linear-gradient(to top, rgba(0,0,0,.55), transparent 55%)`) under overlaid text so white text always passes 4.5:1.
- Meaning in data screens: **Clay = Team A, Outfield green = Team B** consistently; wickets use ball-red with a cross icon; turning points use amber rings. Never rely on colour alone (add icons, labels, dashed vs. solid).
- Text contrast: all pairs checked to WCAG AA; white on `--clay` `#B56743` is approx 4.0:1, so use **bold or 18 px+ text on clay**, or use `--clay-deep` for small text.
 
---
 
## 4. Typography
 
| Role | Font (recommended) | Notes |
|---|---|---|
| Everything | **Inter Tight / Inter** (or Geist / Manrope as alternatives) | The reference uses a clean neo-grotesque with tight tracking |
| Numbers/scores | Same family, `font-variant-numeric: tabular-nums` | Aligned columns in scorecards |
| Indic scripts | Noto Sans Devanagari / Oriya / Bengali | Loaded per language |
 
| Token | Mobile -> Desktop | Weight | Tracking | Line height |
|---|---|---|---|---|
| `display` (hero) | 38 -> 72 px | 600 | -0.03em | 1.02 |
| `h1` (section headline) | 30 -> 52 px | 600 | -0.025em | 1.08 |
| `h2` | 22 -> 32 px | 600 | -0.02em | 1.15 |
| `h3` (card title) | 18 -> 22 px | 600 | -0.01em | 1.25 |
| `body` | 16 px | 400 | 0 | 1.55 |
| `small` | 13-14 px | 400-500 | 0 | 1.5 |
| `tag` (outlined pill text) | 12 px | 500 | 0.01em | 1 |
| `stat-xl` | 36 -> 64 px | 600 | -0.03em | 1 |
 
Rules: headlines are centred or left-aligned, max 2-3 lines; supporting text is small and grey (like the reference); never below 16 px for form inputs on mobile.
 
---
 
## 5. Shape, Space & Elevation
 
| Item | Value |
|---|---|
| Card radius | **28 px** (large cards), 20 px (small cards), 14 px (inner image tiles) |
| Pill radius | 999 px (buttons, tags, chips, search) |
| Page frame | Content sits inside a rounded frame inset 12-16 px from the viewport edge on desktop (as in the video); edge-to-edge with 8 px margins on mobile |
| Spacing scale | 4, 8, 12, 16, 24, 32, 48, 80, 120 |
| Section gap | 24 px between cards; 96-120 px between major sections (desktop) |
| Elevation | Almost flat. Cards use no border on grey canvas, or a 1px `--line` on white. Floating mini-cards use `0 12px 32px rgba(0,0,0,.12)`. Hover lift: translateY(-4px) plus a softer, larger shadow |
| Image treatment | Rounded 20-28 px, `object-fit: cover`, subtle 1.04 -> 1.0 scale-in on reveal |
 
---
 
## 6. Core Components (Matched to the Reference)
 
### 6.1 Pill button with arrow (primary)
- Black pill, white 15-16 px medium label, **circular white icon-button at the right end** containing a diagonal arrow (north-east).
- Height 48 px (min 44 px touch). Padding: 8 px left/right around the arrow circle.
- Variants: **black on light** (default), **white on photo/clay** (as in the hero and pricing cards), **outlined** (secondary).
- Hover: the arrow circle rotates 45 degrees (ends pointing right-up -> right), pill grows 2-4 px in width, 200 ms. Press: scale .97.
 
### 6.2 Outlined micro-tag
- 12 px text, 1px border (`--line` on light cards; `rgba(255,255,255,.6)` on photos), 6 x 12 px padding, pill-shaped, optional frosted background on photos.
- Used for: match format (T20, ODI), data quality ("Estimated"), categories ("Powerplay"), badges ("Popular", "Best Seller" -> "Man of the Match").
 
### 6.3 Carousel controls
- Two 44 px circles: **prev (outlined)** and **next (filled black)**. The disabled one is faded (40%).
- Swipe on touch; arrow keys on desktop; scroll-snap with inertia; a "1 / 5" counter on feature carousels.
 
### 6.4 Highlight word
- Inline `<mark>`-style element with green (`--outfield`) background, white text, 6-10 px horizontal padding, 8-10 px radius. Max 2 per headline. Example: *"Find where the match was **won**."*
 
### 6.5 Photo card with frosted label
- Photo fills the card; a frosted-glass strip (`backdrop-filter: blur(14px); background: rgba(255,255,255,.18)`) at the bottom holds the title and a small tag; a circular arrow button sits at the corner.
 
### 6.6 Floating utility card
- Small white (or black) card overlapping a larger card's corner, e.g. "Download our app" on the hero and "Share this report" with avatars on the report. Slight float animation (see section 8).
 
### 6.7 Colour-block card
- Full clay or outfield card with a faint large line-art swirl graphic in a lighter tint (as in the pricing cards), centred text, black price/stat pill and white circular arrow button.
 
### 6.8 Floating logo badge
- 48-56 px black circle with the CricIQ mark, fixed top-left of the content frame; expands on hover into a pill showing the menu. Also acts as the navigation trigger on mobile.
 
### 6.9 Footer card
- White rounded card: logo, tagline with highlighted words, link columns (Product, About, Social as outlined pills), email field with "Start" pill button, legal row beneath.
 
---
 
## 7. Page Designs (Reference Style Applied to CricIQ)
 
### 7.1 Landing page (mirrors the video's flow)
 
| Order | Section | Content (cricket version) | Reference match |
|---|---|---|---|
| 1 | **Hero card** | Full-bleed cricket photo (batter mid-shot, floodlit or sunny outfield). Headline bottom-left: **"Every scorecard has a story."** Sub-line and a white pill button "Analyse a match ->". Floating white card bottom-right: "Upload a scorecard" with PDF / photo / link icons | "Refresh, Relax..." hero with "Download Our App" card |
| 2 | **Welcome strip** (3 columns) | Left photo card (tag: "Awards"), centre text "Where grassroots cricket meets pro-level analysis" + black "Get started ->" pill + carousel arrows, right photo card (tag: "Win probability") | "Welcome to Rallyo Club" row |
| 3 | **Discover section** | Tabs-as-pills **[Awards] [Match story] [Ask AI]**; left giant headline "Discover the match behind the scorecard"; right **clay card** with image, supporting copy, black "Try a sample ->" pill and "1 / 5" counter; black "Refer a friend" mini-card bottom-left -> "Share your report" with avatars | "Discover Excellence in Courts" section |
| 4 | **Features carousel** | Title "Explore what CricIQ finds" in a white big card; 4 tall photo/colour tiles (Awards, Turning points, Phases, Chat) each with frosted label, tag, circular arrow; carousel arrows below | "Explore Our Facilities" |
| 5 | **Bento highlights** | One large photo card ("Accuracy: checks every total"), one small ring-chart card (animated donut), one small photo card, headline with highlighted words: "Providing **instant** analysis to turn **scorecards** into insight" | "We aim to empower athletes..." bento |
| 6 | **Pricing / Plans** | Two big colour-block cards: **Free** (clay) and **Pro** (outfield green or photo), black price pills, tags "Popular" / "Best Seller", white arrow buttons | "Find the Perfect Plan" |
| 7 | **Team / Community strip** | Rounded player-style portrait cards, one clay "Join the community" card in the row (user-generated sample reports or ambassador cricketers, licensed) | "Meet the dedicated team" |
| 8 | **Footer card** | As in 6.9; tagline "Your Game, **Your Way**" -> "Your Match, **Your Story**" | Footer card |
 
### 7.2 Upload page (the product's front door)
- Page uses the same canvas. One large white card centred; dashed border in `--clay` on drag-over; "Choose files" black pill; pasted-link field with a black "Analyse ->" pill; recent uploads as photo-less cards below.
- Processing state: card morphs (layout animation) into a progress card with a ball-path animation and stage text.
 
### 7.3 Review screen
- White card with the editable scorecard table; low-confidence cells use soft amber fill; sticky bottom pill bar "Totals match -> Analyse" on mobile.
 
### 7.4 Match report (data screen in the same language)
- **Header card (full width):** result headline in `h1`, team scores as `stat-xl`, tags (T20, Estimated), actions as pill buttons (Share, Export).
- **Award row:** four cards. **Man of the Match = clay colour-block card** with player photo slot/initial avatar and a white circular arrow ("See breakdown"). The other three are white cards with tags.
- **Win-probability card:** large white card; line in clay (Team A) and outfield (Team B); amber ring at turning points; scrub handle with floating black pill tooltip showing "Over 15 | +24%".
- **Turning points:** horizontal carousel of small cards with circular prev/next controls.
- **Phase breakdown:** bento of three cards (Powerplay, Middle, Death) each with a mini donut and "winner" highlight pill.
- **Ask this match:** black card with a white input pill and suggestion tags.
 
### 7.5 Chat ("Ask")
- Black or white message bubbles in pill-rounded shapes (user = black, AI = white card); stat mini-cards inside answers; source tags as outlined pills; the input is a full-width pill with a circular black send button.
 
### 7.6 My Matches / Profiles
- Card grid mirroring the team strip: each match is a rounded card with the result, a sparkline, and tags; player profile cards use the portrait-card style with frosted name labels.
 
---
 
## 8. Motion & Smoothness (How the Reference Feels)
 
### 8.1 What the video shows
- Sections **slide in from below and overlap** the previous one as you scroll (cards stacking).
- The hero image **fills the frame, then shrinks into a rounded card** as the page scrolls; the floating logo badge stays pinned.
- Carousels **ease** between slides with soft deceleration; cards crossfade.
- Cursor and hover feedback is subtle and quick.
 
### 8.2 Timing tokens (recommended)
 
| Token | Value | Use |
|---|---|---|
| `instant` | 100 ms | Press feedback |
| `fast` | 180 ms | Hover, arrow rotation, tags |
| `base` | 320 ms | Card reveals, tabs, carousels |
| `slow` | 600 ms | Section reveals, hero transition |
| `chart` | 1000-1400 ms | Chart draw-in, count-up |
| Easing out | `cubic-bezier(.22, 1, .36, 1)` | Anything arriving |
| Easing in-out | `cubic-bezier(.65, 0, .35, 1)` | Anything moving between states |
| Spring | stiffness 260, damping 28 | Drag, sheets, toggles |
 
### 8.3 Signature motions
 
1. **Hero-to-card scroll:** the hero card starts nearly full-viewport (small margin), then scales/rounds into place as the next section approaches (scroll-linked, scrub tied to scroll position).
2. **Stacked sections:** each major section uses `position: sticky` so the next card slides up and covers it with a slight scale-down (0.96) and dim (opacity .85) on the section underneath.
3. **Staggered reveal:** children fade up 24 px with 70 ms stagger the first time they enter the viewport (once only).
4. **Arrow-circle hover:** the arrow inside the circle rotates 45 degrees and the circle's fill inverts, 180 ms.
5. **Carousel:** scroll-snap with eased programmatic movement of 320 ms; incoming card scales .96 -> 1, outgoing fades slightly; pagination counter animates digits upwards like a ticker.
6. **Highlight pill wipe:** the green highlight behind a word **wipes left to right** (scaleX 0 -> 1, origin left) 500 ms after the headline appears.
7. **Floating mini-cards:** a 6 s ease-in-out loop of +/-6 px translateY (disabled with reduced motion).
8. **Image reveal:** photos start at scale 1.08 with a clip-path rounded reveal, settle to 1.0 over 800 ms.
9. **Count-up and chart draw:** numbers count up; win-probability line draws left to right; turning-point rings pop with a spring.
10. **Scrubber:** dragging the chart handle updates numbers in real time, with the tooltip pill following with a 60 ms lag for smoothness.
11. **Page transitions:** shared-element morph from a match card into the report header (View Transitions API, fade fallback).
12. **Skeletons:** shimmering rounded rectangles that match final card shapes.
 
### 8.4 Smoothness rules
- Animate **transform and opacity only**; use `will-change` only while animating.
- Use **Lenis** (or native `scroll-behavior`) for inertial smooth scroll on desktop **only**; never on touch devices or inside charts and horizontal carousels.
- Scroll-linked animation through **GSAP ScrollTrigger** or the native **CSS scroll-timeline** where supported; fall back to simple reveals elsewhere.
- Target 60 fps on mid-range phones; heavy image sections use lower-resolution sources on mobile.
- `prefers-reduced-motion`: disable stacking/scaling, floating loops, count-up and wipes; keep 120 ms fades.
- No animation blocks interaction; every transition is interruptible.
 
---
 
## 9. Imagery & Iconography
 
- **Photography:** large, high-quality cricket action: batters, bowlers in delivery stride, close-ups of the ball, stumps in golden light, crowded club grounds. Must be **licensed or self-commissioned** (do not use photos from the reference video). Keep tone sunny, natural and slightly warm to match the clay and green palette.
- **Photo treatment:** rounded corners, subtle warm grade, bottom gradient for text.
- **Illustration:** only the large faint line-art swirl in colour-block cards (a ball-trajectory curve works well for cricket).
- **Icons:** 1.75 px rounded-stroke line icons (Lucide), diagonal arrow as the signature; custom glyphs for ball, bat, stumps, helmet, boundary, wicket.
- **Avatars:** circular, overlapped stack of 3 (as in "Refer a friend"); initials on tinted circles when no photo.
 
---
 
## 10. Responsive Behaviour
 
| Breakpoint | Layout |
|---|---|
| **< 480 (phones)** | Single column; hero card is ~70% of viewport height with the headline over the image; floating card moves below the hero as a full-width card; carousels become swipeable rows showing 1.15 cards (peek of the next); bento stacks; pricing cards stack; floating logo badge top-left; **bottom tab bar** (Home, Matches, Upload (centre black pill), Ask, Profile) appears on app screens; footer link columns collapse into accordions |
| **480-767** | 2-up tiles, larger hero text, stat cards in 2 columns |
| **768-1023 (tablet)** | 2-column grids (welcome strip becomes 2 + 1), bento 2 columns, chat as a docked slide-over |
| **1024-1439 (laptop)** | Full desktop composition from section 7.1, framed page with 12-16 px inset |
| **1440+** | Container capped at 1320 px, larger type steps, same composition |
| **Landscape phone** | Hero height 100svh, nav collapses to icons |
 
Rules: use container queries so cards adapt to their own width; use `svh/dvh` for full-screen sections; honour `env(safe-area-inset-*)`; tables scroll inside their own container with a fade hint; charts re-compute ticks and labels at small sizes; hover effects only under `@media (hover:hover)`; touch targets >= 44 px; images use `srcset` and AVIF/WebP.
 
---
 
## 11. UX Behaviours
 
- **Navigation:** floating logo badge + minimal pill menu; command palette (Cmd/Ctrl+K); breadcrumbs on report pages.
- **Progressive disclosure:** headline answer first; "See breakdown" opens a bottom sheet (mobile) or side panel (desktop).
- **Microcopy:** friendly and short ("Drop a scorecard", "Where did it turn?"). Cricket terms get tooltips for newcomers.
- **States:** every screen has designed loading (skeletons), empty (line-art + one action), error (what happened + retry) and offline states.
- **Undo over confirm:** reversible destructive actions via a toast (bottom on mobile, top-right on desktop).
- **Persistence:** theme, language, last tab remembered; reports readable offline (PWA).
- **Localisation:** English, Hindi, Odia, Bengali, Tamil, Telugu; layouts tolerate 30% longer strings; large headlines use `text-wrap: balance`.
- **Keyboard:** `/` search, `[` `]` switch innings, arrows scrub the chart, `Esc` closes panels.
- **Sharing:** "Share card" renders a 1080 x 1350 image in the same style (clay or green colour-block, big stat, win-probability line).
 
---
 
## 12. Accessibility (WCAG 2.2 AA)
 
- Semantic HTML (real buttons/links/tables), headings in order, landmarks.
- Contrast checked for every token pair; white-on-clay only for 18 px+ or bold text.
- Visible 2 px focus ring (offset 2 px) in `--ink` on light and white on dark, never removed.
- Carousels: arrow buttons labelled ("Next slide"), `aria-live="polite"` for slide changes, swipe not the only way to navigate, autoplay off by default.
- Charts: text summary + "View as table" for every chart; colour never the only differentiator.
- Frosted labels on photos have a minimum 4.5:1 contrast guaranteed by the gradient underlay.
- Reduced-motion and forced-colours modes supported; 200% zoom without loss of content.
 
---
 
## 13. Performance Budget
 
| Metric | Target |
|---|---|
| LCP | < 2.2 s on mid-range 4G (hero image preloaded, AVIF, sized by `srcset`) |
| INP | < 200 ms |
| CLS | < 0.05 (reserve space for every image and card) |
| Initial JS | < 170 KB gzip per route; GSAP/Lenis loaded only on the landing page |
| Fonts | 1 variable family, subset, `font-display: swap` |
| Animation | >= 55 fps; scroll handlers passive; use IntersectionObserver for reveals |
 
Photo-heavy sections: lazy-load below the fold, blur-up placeholders (tiny base64), video backgrounds optional and off on data-saver / reduced-motion.
 
---
 
## 14. Design Tokens
 
```css
:root {
  --canvas:#F2F2F2; --card:#FDFDFD; --ink:#0A0A0A; --ink-2:#585451; --line:#DFDFE1;
  --clay:#B56743; --clay-deep:#8F4D2E;
  --outfield:#3F7A5C; --outfield-deep:#2F5D46;
  --sage:#9FA98A; --sky:#9AAEC8; --ball-red:#C8412B; --amber:#B7791F;
 
  --r-card:28px; --r-card-sm:20px; --r-img:14px; --r-pill:999px;
  --s-1:4px; --s-2:8px; --s-3:12px; --s-4:16px; --s-6:24px; --s-8:32px; --s-12:48px; --s-20:80px;
 
  --t-instant:100ms; --t-fast:180ms; --t-base:320ms; --t-slow:600ms; --t-chart:1200ms;
  --ease-out:cubic-bezier(.22,1,.36,1);
  --ease-in-out:cubic-bezier(.65,0,.35,1);
 
  --font:"Inter Tight","Inter",system-ui,sans-serif;
}
@media (prefers-color-scheme: dark){
  :root:not([data-theme="light"]){
    --canvas:#0E0F0E; --card:#181A18; --ink:#F2F2F2; --ink-2:#A3A8A2; --line:#2A2D2A;
    --clay:#D0805B; --outfield:#58B07F;
  }
}
@media (prefers-reduced-motion: reduce){
  *,*::before,*::after{animation-duration:.01ms!important;transition-duration:120ms!important;scroll-behavior:auto!important}
}
.pill-btn{display:inline-flex;align-items:center;gap:12px;background:var(--ink);color:var(--canvas);
  border-radius:var(--r-pill);padding:6px 6px 6px 22px;min-height:48px;font-weight:500;
  transition:transform var(--t-fast) var(--ease-out)}
.pill-btn .arrow{width:36px;height:36px;border-radius:50%;background:#fff;color:#000;display:grid;place-items:center;
  transition:transform var(--t-fast) var(--ease-out)}
.pill-btn:hover .arrow{transform:rotate(45deg)}
.hl{background:var(--outfield);color:#fff;padding:0 .3em;border-radius:.3em}
```
 
---
 
## 15. Recommended UI Tech
 
| Need | Choice |
|---|---|
| Framework | Next.js + TypeScript |
| Styling | Tailwind CSS with tokens above mapped into the config |
| Primitives | Radix UI / shadcn/ui (accessible dialogs, tabs, sheets, tooltips) |
| UI animation | **Framer Motion (Motion)** for layout, spring, gesture and shared-element transitions |
| Scroll storytelling | **GSAP ScrollTrigger** (hero-to-card, stacked sections) |
| Smooth scroll | **Lenis** (desktop only) |
| Carousels | Embla Carousel (lightweight, accessible, snap + inertia) |
| Charts | D3 + React, custom SVG win-probability chart |
| Icons | Lucide |
| Theming | next-themes |
| Gestures | @use-gesture/react |
| Share images | satori + @vercel/og |
| Testing | Storybook, Playwright visual tests at 5 breakpoints, axe-core, Lighthouse CI |
 
---
 
## 16. QA Checklist
 
- [ ] Landing page matches the 8-section flow on desktop and degrades cleanly on 320-390 px
- [ ] Black pill + circular arrow is the only primary button style
- [ ] Max two saturated colour blocks visible at once
- [ ] All text-on-photo uses the gradient/frosted underlay and passes AA
- [ ] Scroll feels continuous: no jank at 60 fps on a mid-range Android phone
- [ ] Reduced-motion mode removes stacking, floating and count-up
- [ ] Carousels work by swipe, arrows and keyboard
- [ ] Data screens reuse the same cards, pills and arrows as the marketing pages
- [ ] Estimated data labelled everywhere
- [ ] Photos are licensed; no assets copied from the reference video
 
---
 
*Pairs with `requirements.md` (features and tech stack). Reference used for style only; no content, branding or imagery from it is to be reused.*
 