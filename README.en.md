# Madar Academy for Digital Skills

A static frontend website built purely with **HTML & CSS** (no JavaScript), using a primary right-to-left direction (`lang="ar" dir="rtl"`). The project consists of **5 main pages** in the root directory plus **2 helper pages** inside `widgets/` rendered via nested `<iframe>` elements to demonstrate navigation targets (`_self`, `_parent`, `_top`).

> The Arabic version of this documentation is available at: [README.md](README.md)

---

## 1. Project Structure

```text
madar-final-project/
├── index.html                          # Home page (hero section, featured tracks, skills board, CTA strip)
├── courses.html                        # Courses catalog (6 tracks across 2 groups with quick-jump links)
├── course.html                         # Course details (breadcrumb, sticky summary, syllabus, nested iframe, MDN resources)
├── schedule.html                       # Schedule page (scrollable upcoming sessions, reminder card, weekly table)
├── contact.html                        # Contact page (contact channels, FAQ, stacked notice cards)
├── README.md                           # Main project documentation (Arabic)
├── README.en.md                        # Main project documentation (English)
├── assets/
│   └── guide.pdf                       # Downloadable course guide PDF
├── css/
│   ├── shared.css                      # Design tokens (:root), base styles, shared layout/components, and states
│   ├── index.css                       # Home page styles (hero grid, dark preview panel, 6-tile skills board)
│   ├── courses.css                     # Courses page styles (quick-jump bar and course card adjustments)
│   ├── course.css                      # Course details styles (2-column grid, sticky summary, syllabus, iframe sizing)
│   ├── schedule.css                    # Schedule page styles (scrollable sessions box and responsive table)
│   ├── contact.css                     # Contact page styles (contact/FAQ grids and stacked notice cards)
│   ├── preview.css                     # Outer iframe preview styles (widgets/preview.html)
│   └── session-card.css                # Inner iframe session card styles (widgets/session-card.html)
├── widgets/
│   ├── preview.html                    # Helper page 1: outer preview embedded in course.html
│   └── session-card.html               # Helper page 2: inner session card embedded in widgets/preview.html
└── screenshots/                        # Responsive test screenshots across 3 viewports per page
    ├── index-desktop.png
    ├── index-tablet.png
    ├── index-mobile.png
    ├── courses-desktop.png
    ├── courses-tablet.png
    ├── courses-mobile.png
    ├── course-desktop.png
    ├── course-tablet.png
    ├── course-mobile.png
    ├── schedule-desktop.png
    ├── schedule-tablet.png
    ├── schedule-mabile.png
    ├── contact-desktop.png
    ├── contact-tablet.png
    ├── contact-mobile.png
    ├── widgets_preview-desktop.png
    ├── widgets_preview-tablet.png
    ├── widgets_preview-mobile.png
    ├── widgets_session-card-desktop.png
    ├── widgets_session-card-tablet.png
    └── widgets_session-card-mobile.png
```

---

## 2. How to Open and Run the Site

1. Open the project folder in your editor (e.g., VS Code), starting from `index.html`.
2. Serve the project through a **local HTTP server** such as the **Live Server** extension (or `python -m http.server` / `npx serve`) rather than opening files directly via `file://`.
3. **Why a local server is recommended**:
   - Properly tests nested `<iframe>` navigation (`widgets/preview.html` and `widgets/session-card.html`) with `target="_self"`, `target="_parent"`, and `target="_top"` without `file://` origin restrictions.
   - Allows inspecting the `Referer` HTTP header on external links (`rel="noopener"` vs. `rel="noreferrer"`) in Browser DevTools (Network tab).
   - Ensures consistent browser handling of the `download` attribute on `assets/guide.pdf`.
4. **Portability with relative paths**:
   - All root pages reference assets and stylesheets with relative paths (`css/shared.css`, `assets/guide.pdf`, `widgets/preview.html`, and sibling `.html` files).
   - Both pages inside `widgets/` use `../` relative paths (`../css/shared.css`, `../courses.html`, `../schedule.html`, `../contact.html`).
   - Moving or extracting the project into any new folder keeps all links, styles, iframes, and `assets/guide.pdf` downloads working without edits.

---

## 3. Shared Components

`css/shared.css` defines the `:root` design tokens, base resets, layout primitives, and reusable components shared across the site:

| Class / Component | Description & Role | Pages Used In |
| :--- | :--- | :--- |
| `.container` | Centered wrapper with `max-width: 1120px` and `24px` inline padding (`16px` below `640px`) | All 5 main pages (`index.html`, `courses.html`, `course.html`, `schedule.html`, `contact.html`) |
| `.header-site` (with `.header-site__inner`, `.brand-link`, `.brand-mark`, `.brand-name`, `.brand-tagline`, `.nav-list`) | Top site header, Madar brand mark, and main navigation with `aria-current="page"` state | All 5 main pages |
| `.footer-site` (with `.footer-site__grid`, `.footer-site__note`, `.footer-site__bottom`) | Dark footer (`#172B44`) with a 3-column grid and `96px` bottom padding | All 5 main pages |
| `.section` | Consistent vertical section spacing (`48px` desktop, `32px` below `640px`) | All 5 main pages |
| `.page-intro` | Top intro header block for inner pages | `courses.html`, `course.html`, `schedule.html`, `contact.html`, `widgets/preview.html` |
| `.heading-section` | Section header row with title, optional description, and side link/count | All 5 main pages |
| `.grid-3` | 3-column card grid collapsing to 2 columns below `1024px` and 1 column below `640px` | `index.html`, `courses.html` |
| `.cta-strip` | Call-to-action banner with mint surface (`#E1F3EF`) | `index.html`, `courses.html`, `schedule.html`, `contact.html` |
| `.card` | Standard white surface card with `#D7E0EA` border, `16px` radius, `24px` padding | All 5 main pages + `widgets/session-card.html` |
| `.card-course` (with `__header`, `__symbol`, `__desc`, `__meta`) | Flexible course track card with symbol banner, badge, description, meta row, and full-width button | `index.html`, `courses.html` |
| `.badge` & `.badge--warm` | Pill badge (`border-radius: 999px`) in primary mint or warm amber (`#F59E0B`) | `index.html`, `courses.html`, `course.html`, `schedule.html`, `contact.html`, `widgets/preview.html` |
| `.btn` & `.btn-group` | Base button styling (`min-height: 44px`) and wrapping flex button container | `.btn`: all 5 main pages + `widgets/session-card.html` / `.btn-group`: `index.html`, `widgets/session-card.html` |
| `.primary-btn` | Primary action button (`#0F766E`, hover `#115E59`) | All 5 main pages |
| `.secondary-btn` | Secondary action button with white background and `#D7E0EA` border | `index.html`, `courses.html`, `course.html`, `schedule.html`, `widgets/session-card.html` |
| `.sub-title` | Small bold eyebrow label above headings | `index.html`, `courses.html`, `schedule.html`, `contact.html` |
| `.muted-text` | Secondary text style (`#526477`, `13px`) | All 7 HTML files (5 main pages + 2 `widgets/` pages) |
| `.divider` | Horizontal separator rule defined in `css/shared.css` | Defined in `css/shared.css` |
| `.help-fab` | Fixed floating circular help link (`؟`) at the inline-end edge linking to `contact.html` | All 5 main pages |

---

## 4. CSS Grid & Alignment Decisions

### Alignment Usage Across the Project
- **Item alignment inside grid cells (`align-items` / `justify-items`)**:
  - In `css/index.css` (`.skills-grid`): `justify-items: center; align-items: center;` centers each `.skill-tile` (`140px × 44px`) horizontally and vertically inside its grid cell (`180px × 64px`).
  - In `css/index.css` (`.hero-grid`): `align-items: center;` vertically centers the hero text column alongside the dark `.hero-panel`.
  - In `css/course.css` (`.course-layout`) and `css/schedule.css` (`.schedule-grid`): `align-items: start;` prevents the `320px` sidebar from stretching to match the main column height, which is required for `position: sticky` in `course.html`.
- **Track group alignment (`justify-content` / `align-content`)**:
  - In `css/index.css` (`.skills-grid`): `justify-content: center; align-content: center;` centers the entire `3 × 2` track grid horizontally and vertically inside `.skills-box`.
- **Single-item override (`justify-self` / `align-self`)**:
  - In `css/index.css` (`.skill-tile--devtools` on the `DevTools` tile in `index.html`):
    ```css
    .skill-tile--devtools {
      justify-self: start;
      align-self: end;
      background-color: var(--color-dark);
      color: var(--bg-surface);
    }
    ```
    This intentionally overrides the default `center / center` cell alignment for `DevTools` only, placing it at the inline-start (right in RTL) and block-end (bottom) of its cell.

### Free-Space Calculation in the Skills Board (`#skills-board` in `index.html`) at `1440px`
- **Horizontal calculation**:
  - Inner content width of `.container` (`max-width: 1120px` minus `24px × 2` inline padding ≈ `1072px`, or `1070px` nominal inner width).
  - Total width of columns and gaps in `.skills-grid` (`grid-template-columns: repeat(3, 180px); gap: 24px;`):
    - 3 columns: $3 \times 180 = 540\text{px}$
    - 2 gaps: $2 \times 24 = 48\text{px}$
    - Total track + gap width: $540 + 48 = 588\text{px}$
  - **Remaining horizontal free space**: $1070 - 588 = 482\text{px}$ (or $1024 - 588 = 436\text{px}$ inside `.skills-box`'s own `24px` padding on each side).
- **Vertical calculation**:
  - `.skills-box` has an explicit `height: 280px` with `24px × 2 = 48px` vertical padding, leaving $232\text{px}$ of inner height.
  - Total height of rows and gap in `.skills-grid` (`grid-template-rows: repeat(2, 64px); gap: 24px;`):
    - 2 rows: $2 \times 64 = 128\text{px}$
    - 1 gap: $24\text{px}$
    - Total row + gap height: $128 + 24 = 152\text{px}$
  - **Remaining vertical free space**: $232 - 152 = 80\text{px}$ within the `280px` box.
- **Why `justify-content` and `align-content` need extra space**:
  - `justify-content` has no visible effect if the columns consume the entire available width (e.g., using `1fr` or fixed widths matching the container), because there is `0px` of remaining space to distribute.
  - Likewise, `align-content` requires explicit extra height (`height: 280px` on `.skills-box`) because an auto-height grid container shrinks to fit its rows and gaps, leaving `0px` of vertical free space.

---

## 5. Link Testing & Nested Iframe `target` Experiments

### Site-Wide Link Verification
- **Internal navigation**: All relative links across `index.html`, `courses.html`, `course.html`, `schedule.html`, and `contact.html` (header, cards, CTAs, and footer) work correctly.
- **Fragment / anchor links (`#`)**:
  - `#foundation-tracks` and `#applied-tracks` in `courses.html`.
  - `#syllabus` in `course.html`, `schedule.html`, and footer links (`course.html#syllabus`).
  - `schedule.html#week-1` from the "شاهد المواعيد" button in `course.html`.
  - `contact.html#faq` from footer links.
  - `[id] { scroll-margin-top: var(--space-6); }` (`24px`) in `css/shared.css` ensures comfortable top breathing room when jumping to anchors.
- **Contact links**: `mailto:hello@madar.example` and `tel:+96260000000` in `contact.html` use `dir="ltr"` for proper formatting inside RTL layout.
- **Download links**: `assets/guide.pdf` with `download` in `course.html`, `schedule.html`, and `contact.html` triggers direct file download when served over a local HTTP server.

### Nested Iframe `target` Results (`widgets/session-card.html`)
Tested from a **fresh load of `course.html`** before each click (where `course.html` is `_top`, `widgets/preview.html` is `_parent`, and `widgets/session-card.html` is `_self`):

| Link & Label | `target` Attribute | Which Frame Changed? | Did the Main Page Title Change? | Where Did Surrounding Content Remain? |
| :--- | :--- | :--- | :--- | :--- |
| `../courses.html` ("داخل الإطار") | `target="_self"` | Only the innermost iframe (`session-card.html` inside `widgets/preview.html`) | **No** — tab title stayed `مدار — تفاصيل الدورة` | Both `course.html` and the outer `widgets/preview.html` frame remained visible around the loaded `courses.html` |
| `../schedule.html` ("داخل المعاينة") | `target="_parent"` | The immediate parent iframe (`iframe.preview-frame` in `course.html`) | **No** — tab title stayed `مدار — تفاصيل الدورة` | All surrounding `course.html` sections (header, summary, syllabus, resources, footer) remained intact |
| `../contact.html` ("في الصفحة كاملة") | `target="_top"` | The entire browser window (top-level frame) | **Yes** — tab title changed to `مدار — تواصل معنا` | No surrounding `course.html` or iframe content remained; `contact.html` replaced the full page |

---

## 6. Difference Between `rel="noopener"` and `rel="noreferrer"`

In `course.html`, the External Resources section includes two `target="_blank"` links to MDN:
- **HTML `<a>` Reference (MDN)** uses `rel="noopener"`:
  - Prevents the newly opened external tab from accessing `window.opener` on `course.html` (mitigating reverse tabnabbing).
  - Still sends the `Referer` HTTP header according to the browser's default referrer policy.
- **CSS Grid Box Alignment Guide (MDN)** uses `rel="noreferrer"`:
  - Provides the same `window.opener` protection as `noopener` in modern browsers.
  - **Also suppresses the `Referer` HTTP header**, so the external site does not receive the originating page URL.
- **Why test via Live Server instead of `file://`?**
  - The `file://` protocol does not send standard HTTP `Referer` headers, whereas serving over `http://localhost` (Live Server) lets you inspect the actual `Referer` header presence (`noopener`) vs. absence (`noreferrer`) in DevTools → Network.

---

## 7. Positioning (`position: sticky` & `position: fixed`)

1. **`position: sticky`**:
   - **Course summary card in `course.html` (`.course-summary`)**:
     - Uses `position: sticky; top: 24px;` inside `.course-sidebar` within `.course-layout` (`align-items: start;`), keeping the summary card pinned `24px` from the top while scrolling on desktop (`≥ 1024px`).
     - Below `1024px` (`@media (max-width: 1023px)`), the layout collapses to one column, `.course-sidebar` moves above main content (`order: -1;`), and `.course-summary` resets to normal flow (`position: static; top: auto;`).
   - **Sessions box header in `schedule.html` (`.schedule-sessions`)**:
     - The dark header bar (`.schedule-sessions__top`) sits above `.sessions-list` (`max-height: 372px; overflow-y: auto;`) inside `.schedule-sessions { overflow: hidden; }`, keeping the header fixed above the scrolling session rows without overlapping content.

2. **`position: fixed`**:
   - **Floating help button (`.help-fab`)**:
     - Positioned with `position: fixed; bottom: 20px; inset-inline-end: 20px; z-index: 10; top: 50%;` (and anchored to `top: auto; bottom: 20px;` below `640px` in `css/courses.css`).
     - **Footer clearance**: `.footer-site` in `css/shared.css` sets `padding-bottom: 96px;` so the bottom of the footer remains fully readable and unobstructed by the floating button.

---

## 8. Two Technical Challenges & Solutions

### Challenge 1: Preventing Page-Level Horizontal Scroll While Allowing Table Scrolling in `schedule.html`
- **Cause**: `.schedule-table` requires `min-width: 640px` to keep its 4 columns legible, which exceeds narrow mobile viewports (`390px` and `320px`) and would trigger horizontal overflow on `body`.
- **Solution**: Wrapped the table in `.table-scroll { overflow-x: auto; }` inside `.schedule-table-box { padding: 0; overflow: hidden; }` in `css/schedule.css`, combined with `minmax(0, 1fr)` on grid tracks and `min-width: 0` on flex/grid children.
- **Verification**: Tested `schedule.html` at `390px` and `320px`; horizontal scrolling stays confined to `.table-scroll` with zero page-level horizontal scrollbar.

### Challenge 2: Sizing Nested Iframes in `course.html` and `widgets/` Without Clipping
- **Cause**: Both embedded iframes (`.preview-frame` in `course.html` and `iframe` in `widgets/preview.html`) use `scrolling="no"`, so wrapped text or buttons on narrow screens would be clipped if heights remained static.
- **Solution**: Set desktop/tablet heights (`height: 320px` in `css/course.css`, `height: 190px` in `css/preview.css`) and increased them at mobile breakpoints (`height: 390px` below `640px` in `css/course.css`, `height: 240px` below `400px` in `css/preview.css`), alongside compact padding and button sizing in `css/session-card.css`.
- **Verification**: Inspected `course.html`, `widgets/preview.html`, and `widgets/session-card.html` across desktop, tablet, and mobile viewports to confirm all text and all 3 buttons render cleanly without clipping.

---

## 9. Tests Performed & Screenshots (`screenshots/`)

### Test Coverage Summary
- **Tested viewports**: `1440px` (desktop), `834px` (tablet), `390px` and `320px` (mobile).
- **Breakpoint boundaries**: Verified layout transitions at `1024px / 1023px` and `640px / 639px` across all main stylesheets, plus `400px` inside `widgets/`.
- **Temporary LTR switch**: Tested switching `dir="rtl"` to `dir="ltr"` to confirm logical properties (`padding-inline`, `margin-inline`, `inset-inline-start`, `inset-inline-end`, `text-align: start`) mirror cleanly.
- **200% Browser Zoom**: Verified readability, wrapping, and button accessibility with no overlapping text.
- **Keyboard Navigation**: Tested `Tab` navigation order and `:focus-visible` outlines (`outline: 3px solid var(--color-primary); outline-offset: 4px;` in `shared.css` and `outline-offset: 2px;` in `session-card.css`).

### Screenshot Inventory (`screenshots/`)

| Page / Widget | Desktop (`1440px`) | Tablet (`834px`) | Mobile (`390px`) |
| :--- | :--- | :--- | :--- |
| Home (`index.html`) | [index-desktop.png](screenshots/index-desktop.png) | [index-tablet.png](screenshots/index-tablet.png) | [index-mobile.png](screenshots/index-mobile.png) |
| Courses (`courses.html`) | [courses-desktop.png](screenshots/courses-desktop.png) | [courses-tablet.png](screenshots/courses-tablet.png) | [courses-mobile.png](screenshots/courses-mobile.png) |
| Course Details (`course.html`) | [course-desktop.png](screenshots/course-desktop.png) | [course-tablet.png](screenshots/course-tablet.png) | [course-mobile.png](screenshots/course-mobile.png) |
| Schedule (`schedule.html`) | [schedule-desktop.png](screenshots/schedule-desktop.png) | [schedule-tablet.png](screenshots/schedule-tablet.png) | [schedule-mabile.png](screenshots/schedule-mabile.png) |
| Contact (`contact.html`) | [contact-desktop.png](screenshots/contact-desktop.png) | [contact-tablet.png](screenshots/contact-tablet.png) | [contact-mobile.png](screenshots/contact-mobile.png) |
| Outer Preview (`widgets/preview.html`) | [widgets_preview-desktop.png](screenshots/widgets_preview-desktop.png) | [widgets_preview-tablet.png](screenshots/widgets_preview-tablet.png) | [widgets_preview-mobile.png](screenshots/widgets_preview-mobile.png) |
| Session Card (`widgets/session-card.html`) | [widgets_session-card-desktop.png](screenshots/widgets_session-card-desktop.png) | [widgets_session-card-tablet.png](screenshots/widgets_session-card-tablet.png) | [widgets_session-card-mobile.png](screenshots/widgets_session-card-mobile.png) |
