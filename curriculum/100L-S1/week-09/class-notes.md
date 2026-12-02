# Week 09: CSS II — Layout

**100L · Semester 1 · Week 09 · Class notes · 120-minute class**

Your portfolio already has semantic HTML, a labelled contact form, colours, borders, padding,
margins and a clean single-column flow from Week 8. Those fundamentals still do the heavy lifting.

Right now, however, every block simply stacks one above another, and fixed widths can break on a
narrow phone screen. Most visitors on campus open links on their phones first, while tutors and
employers may review your work on a wide laptop monitor.

This week you learn modern CSS layout: **Flexbox**, **CSS Grid**, **responsive design**,
**media queries** and **mobile-first development**. You will practise on Mama Titi's Kitchen menu
page, then make your own portfolio responsive. All kitchen examples are ungraded practice; your
portfolio layout decisions are your own.

---

## Pedagogical Roadmap

```mermaid
flowchart TD
    M1["Module 1: One-dimensional layout with Flexbox<br/>• Flex container and items<br/>• Main axis, cross axis and wrap<br/>• justify-content, align-items and gap"]
    --> M2["Module 2: Two-dimensional layout with CSS Grid<br/>• Grid tracks and fr units<br/>• repeat() and auto-fit minmax()<br/>• Choosing Flexbox vs Grid"]
    --> M3["Module 3: Responsive design foundations<br/>• Viewport meta tag<br/>• Fluid widths and images<br/>• Testing widths in DevTools"]
    --> M4["Module 4: Media queries<br/>• Conditional CSS with @media<br/>• Content-driven breakpoints<br/>• Source order and the cascade"]
    --> M5["Module 5: Mobile-first development<br/>• Base styles for narrow screens<br/>• Enhancing upward with min-width<br/>• Touch targets and form flow"]
    --> M6["Module 6: Rookie traps & debugging<br/>• Horizontal overflow at 375px<br/>• Axis and source-order bugs<br/>• Inspect and retest"]
```

### Your two-hour route

| Part | Minutes | What you do |
| :--- | :--- | :--- |
| Warm-up | 10 | Sort 1D vs 2D layouts; predict what breaks on a 375px phone |
| Guided modules | 25 | Predict, watch a live layout change, then explain the result |
| Hands-on exercises | 65 | Level 1: 15 minutes; Level 2: 20; Level 3: 30 |
| Show & tell | 10 | Demonstrate your portfolio at phone width and laptop width |
| Ship | 10 | Save, retest both widths, and read Assignment 06 |
| **Total** | **120** | Transitions and saving are included |

The notes explain more than we can demonstrate live. Keep them open during the exercises.
Pre-reading and Assignment 06 happen outside these two hours.

---

## Module 1: One-Dimensional Layout with Flexbox

### 1. Lining Items Up (The Serving Counter Analogy)

In Week 8, every `<article>`, `<header>` and `<nav>` link behaved according to **normal flow**:
blocks stacked vertically and inline links sat in a line without structured alignment. When you
want a header with the canteen name on the left and navigation links on the right, you switch that
container to **Flexbox**.

> [!NOTE]
> **The Mental Model:** A flex container is a canteen serving counter, and its direct children are
> the trays on that counter. You control the direction the line runs (**main axis**), how trays
> align across it (**cross axis**), and the space between them (`gap`).

```mermaid
flowchart LR
    subgraph Container["Flex container (display: flex; flex-direction: row)"]
        direction LR
        A["Item 1: Brand"] ---|"gap"| B["Item 2: Navigation"]
    end
```

Only the **direct children** of a `display: flex` element become **flex items**. Grandchildren
remain in normal flow unless their own parent is also a flex or grid container.

### 2. Direction, Wrapping and Gap

By default, `display: flex` arranges items in a horizontal row (`flex-direction: row`) and tries to
squeeze them onto a single line (`flex-wrap: nowrap`). On a narrow phone, squeezing can cause text
to collide or overflow the screen. Adding `flex-wrap: wrap` lets items drop cleanly onto the next
line when space runs out.

```css
/* 🔴 Risky on small screens: links stay on one line and may overflow. */
.site-nav {
  display: flex;
  gap: 16px;
}

/* 🟢 Safer: links wrap onto a second row when the screen narrows. */
.site-nav {
  display: flex;
  flex-wrap: wrap;
  gap: 16px;
}
```

Use `gap` on the flex container instead of adding `margin-right` to every child. `gap` puts space
only *between* neighbouring items, never dangling off the end of the row.

### 3. Main Axis and Cross Axis Alignment

Two properties align items inside a flex container:

| Property | Controls | Common values |
| :--- | :--- | :--- |
| `justify-content` | Distribution along the **main axis** | `flex-start`, `center`, `space-between`, `space-around` |
| `align-items` | Alignment along the **cross axis** | `stretch` (default), `flex-start`, `center`, `flex-end` |

```css
.site-header {
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  align-items: center;
  gap: 12px 24px;
}
```

Here, `gap: 12px 24px;` sets `12px` between wrapped rows and `24px` between items in the same row.
`justify-content: space-between;` pushes the brand name to the start and the nav to the end when
both fit on one line. `align-items: center;` vertically centres them against each other.

> [!IMPORTANT]
> If you change `flex-direction: column;`, the axes swap: the **main axis** becomes vertical and
> the **cross axis** becomes horizontal. That means `justify-content` now controls vertical spacing
> and `align-items` controls horizontal alignment.

### 4. Sharing Remaining Space with `flex`

When you want flex items to grow and share leftover space in a row, put `flex: 1;` on the **items**
(not the container):

```css
.dish-header {
  display: flex;
  justify-content: space-between;
  align-items: baseline;
  gap: 12px;
}

.summary-bar {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
}

.summary-bar .stat {
  flex: 1 1 160px; /* grow, shrink, preferred starting width 160px */
}
```

### 🏋️ Try It Now (Drill 1)

1. In VS Code, create a folder called `kitchen-layout` with two files: `menu.html` and `styles.css`.
2. Add this starting HTML to `menu.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Menu · Mama Titi's Kitchen</title>
  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <header class="site-header">
    <h1>Mama Titi's Kitchen</h1>
    <nav class="site-nav" aria-label="Main">
      <a href="#menu">Menu</a>
      <a href="#pickup">Pickup</a>
      <a href="https://campuschop.example">CampusChop</a>
    </nav>
  </header>

  <main>
    <h2 id="menu">Lunch menu</h2>
    <section class="menu-grid">
      <article class="dish">
        <div class="dish-header">
          <h3>Jollof rice</h3>
          <p class="price">₦1,500</p>
        </div>
        <p>Smoky party jollof with grilled chicken or beef.</p>
      </article>
      <article class="dish">
        <div class="dish-header">
          <h3>Beans and plantain</h3>
          <p class="price">₦700</p>
        </div>
        <p>Ewa agoyin served with sweet fried dodo.</p>
      </article>
      <article class="dish">
        <div class="dish-header">
          <h3>Amala</h3>
          <p class="price">₦1,200</p>
        </div>
        <p>Served hot with ewedu and gbegiri.</p>
      </article>
      <article class="dish">
        <div class="dish-header">
          <h3>Zobo and Kunu</h3>
          <p class="price">₦400 / ₦300</p>
        </div>
        <p>Chilled hibiscus drink or spiced millet drink.</p>
      </article>
    </section>
  </main>

  <footer id="pickup">
    <p>Pick up by the faculty building, Monday to Saturday.</p>
  </footer>
</body>
</html>
```

3. In `styles.css`, add `* { box-sizing: border-box; }` plus base colours and padding on `.dish`.
4. Make `.site-header`, `.site-nav` and `.dish-header` flex containers using `gap`,
   `justify-content: space-between;`, `align-items: center;` and `flex-wrap: wrap;`.
5. Save both files, open `menu.html` in Chrome and resize the browser window narrow and wide.

**Expected:** the canteen title and navigation sit on one row on a wide window and wrap cleanly
when narrowed. Each dish title sits on the left of its card with its price aligned on the right.

---

## Module 2: Two-Dimensional Layout with CSS Grid

### 1. Rows and Columns Together (The Canteen Seating Plan Analogy)

Flexbox arranges items along one axis; wrapped flex rows do not force items in row 2 to line up
with the exact column widths of row 1. When you want a grid of cards where both rows and columns
stay aligned, use **CSS Grid**.

> [!NOTE]
> **The Mental Model:** CSS Grid draws a seating plan on the container first — vertical column
> tracks and horizontal row tracks — then places each child card into the next open cell.

```mermaid
flowchart TD
    G["Grid container (display: grid; grid-template-columns: 1fr 1fr)"]
    G --> R1["Row 1: Jollof rice | Beans and plantain"]
    G --> R2["Row 2: Amala | Zobo and Kunu"]
```

### 2. Defining Tracks with `fr` and `repeat()`

```css
.menu-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 20px;
}
```

- `display: grid;` turns `.menu-grid` into a **grid container** and its four `<article>` children
  into **grid items**.
- `1fr 1fr` creates two equal flexible columns. Each `1fr` takes one share of the remaining space
  after `gap` is subtracted.
- `repeat(3, 1fr)` is shorthand for `1fr 1fr 1fr`. You can mix units, such as `2fr 1fr` (main
  content twice as wide as a sidebar).

### 3. Responsive Columns Without Extra Queries: `auto-fit` and `minmax()`

CSS Grid can automatically calculate how many columns fit in the available width:

```css
.menu-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 20px;
}
```

Read this from the inside out:
1. `minmax(220px, 1fr)`: each column must be **at least 220px** wide, and may grow up to `1fr`.
2. `repeat(auto-fit, ...)`: fit as many of those columns as possible on each row, then wrap the rest.

On a 375px phone, only one 220px column fits, so it stretches to 100% width. On a 600px tablet, two
columns fit. On a 1000px laptop, up to four fit automatically.

> [!TIP]
> If a screen could ever be narrower than `220px` (or if your container has wide padding), keep
> your minimum sensible (for example `220px`–`250px`) or pair Grid with a mobile-first single column
> and media queries in Modules 4 and 5.

### 4. Flexbox or CSS Grid?

You will use both on the same page — often nested inside each other.

| Question | Choose | Kitchen example |
| :--- | :--- | :--- |
| Lining items along **one** row or column? | **Flexbox** | `.site-nav` links, `.dish-header` title + price |
| Aligning items across **rows and columns**? | **CSS Grid** | `.menu-grid` dish cards, portfolio project cards |
| Should each item's own content decide its width? | **Flexbox** | Navigation links of different word lengths |
| Should the container enforce equal column widths? | **CSS Grid** | Equal-width project cards |

### 🏋️ Try It Now (Drill 2)

1. In `kitchen-layout/styles.css`, add `display: grid; grid-template-columns: 1fr 1fr; gap: 20px;`
   to `.menu-grid`. Refresh and narrow the window to phone width. Notice how cramped two columns
   look on a narrow screen.
2. Replace `1fr 1fr` with `repeat(auto-fit, minmax(220px, 1fr))`.
3. Save, refresh and drag the browser edge slowly from wide to narrow.

**Expected:** the four dish cards shift smoothly from 4 columns to 2 columns to 1 column without
overlapping or forcing a horizontal scrollbar.

---

## Module 3: Responsive Design Foundations

### 1. Fluid Boxes (The Water-in-a-Container Analogy)

Before writing a single breakpoint, your page should already refuse to break when resized.
**Responsive design** starts with fluid measurements, a proper viewport tag, and images that shrink
with their container.

> [!NOTE]
> **The Mental Model:** Make every container behave like water: let it fill the available width up
> to a comfortable reading ceiling (`max-width`), rather than carving a rigid `800px` stone slab
> that pokes past a 375px phone screen.

```css
/* 🔴 Rigid: forces horizontal scrolling on any screen narrower than 900px. */
main {
  width: 900px;
  margin: 0 auto;
}

/* 🟢 Fluid with a ceiling: fills small screens cleanly, caps at 960px on laptops. */
main {
  width: 92%;
  max-width: 960px;
  margin: 0 auto;
}
```

### 2. The Viewport Meta Tag

Every HTML page in your portfolio (`index.html`, `contact.html`, `thanks.html`) must include this
line in `<head>`:

```html
<meta name="viewport" content="width=device-width, initial-scale=1">
```

- `width=device-width` tells the mobile browser to match the CSS viewport width to the phone's
  actual screen width (for example 375px or 390px) instead of pretending to be a 980px desktop.
- `initial-scale=1` starts the page at 100% zoom. Never add `user-scalable=no` or
  `maximum-scale=1`, because people with low vision rely on pinch-to-zoom.

> [!WARNING]
> Without the viewport meta tag, your mobile media queries may never trigger on a real smartphone,
> because the phone reports a simulated desktop width of around 980px.

### 3. Fluid Media and Long Content

Images and long unbroken URLs are the two most common causes of accidental sideways scrolling:

```css
img {
  max-width: 100%;
  height: auto;
  display: block;
}
```

`max-width: 100%` ensures an image never grows wider than its parent container. `height: auto`
preserves its aspect ratio so faces and food photos never look squashed.

### 4. Testing Widths in Browser DevTools

You do not need four physical phones to test responsive layouts:

1. Right-click your page in Chrome or Edge and choose **Inspect**.
2. Click the **Toggle Device Toolbar** icon (phone/tablet icon at the top-left of DevTools, or
   press `Ctrl+Shift+M` on Windows/Linux, `⌘⇧M` on macOS).
3. Choose **Responsive** in the top bar and test at three widths:
   - **375px** — typical smartphone
   - **768px** — tablet / small split-screen window
   - **1200px** — laptop screen
4. Watch the bottom of the viewport: a horizontal scrollbar at 375px is a bug to fix.

### 🏋️ Try It Now (Drill 3)

1. Temporarily set `main { width: 900px; }` in `kitchen-layout/styles.css`.
2. Open DevTools Device Toolbar and set the width to **375px**. Observe the horizontal overflow.
3. Change `main` to `width: 92%; max-width: 960px; margin: 0 auto;`. Refresh and check again at
   375px, 768px and 1200px.

**Expected:** at `width: 900px`, the 375px preview forces sideways scrolling. With `width: 92%`
and `max-width: 960px`, the horizontal scrollbar disappears at every test width.

---

## Module 4: Media Queries

### 1. Conditional Rules (The Folding Table Analogy)

Fluid widths and `auto-fit` grids handle many components automatically. Sometimes, however, you want
a deliberate structural change once the screen is wide enough — for example, placing a sidebar next
to the main content, increasing heading size, or switching a stacked header into a horizontal bar.
A **media query** applies a block of CSS rules *only when* a condition is true.

> [!NOTE]
> **The Mental Model:** A media query is a folding canteen table. When the room is small, keep it
> folded to one side; once the room is wide enough (`min-width`), unfold the extra leaf and lay out
> more columns.

```css
/* Base rule: applies to all screens (including phones). */
.menu-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 16px;
}

/* Conditional rule: applies only when the viewport is at least 700px wide. */
@media (min-width: 700px) {
  .menu-grid {
    grid-template-columns: 1fr 1fr;
    gap: 24px;
  }
}
```

Read `@media (min-width: 700px)` as: *"If the browser viewport is 700px wide or wider, also apply
these rules."*

```mermaid
flowchart LR
    W["Browser viewport width"] -->|"Less than 700px"| S["1 column · 16px gap"]
    W -->|"700px or wider"| L["2 columns · 24px gap"]
```

### 2. Choose Breakpoints From Your Content

A **breakpoint** is the width where a media query changes the layout. Beginners often copy exact
phone model widths (`390px`, `414px`, `834px`) from old blog posts. Devices change every year; your
content is what matters.

Instead, resize your own page slowly in DevTools:
- Start narrow (320px–375px) and widen the viewport.
- Stop where lines of text become uncomfortably wide or where cards have obvious spare room.
- Place your breakpoint there — common, practical ranges are around `600px–768px` (tablet) and
  `960px–1024px` (laptop).

### 3. Cascade and Source Order Still Apply

A media query does **not** add extra specificity to the selectors inside it. If a base rule with
the same specificity appears *after* the media query, the base rule wins at every width.

```css
/* 🔴 Wrong order: the base rule below overrides the media query at all widths. */
@media (min-width: 700px) {
  .menu-grid { grid-template-columns: 1fr 1fr; }
}
.menu-grid { grid-template-columns: 1fr; }

/* 🟢 Right order: base rules first, media queries after them. */
.menu-grid { grid-template-columns: 1fr; }
@media (min-width: 700px) {
  .menu-grid { grid-template-columns: 1fr 1fr; }
}
```

### 🏋️ Try It Now (Drill 4)

1. In `kitchen-layout/styles.css`, set `.menu-grid` to `grid-template-columns: 1fr;` as the base rule.
2. Below it, add `@media (min-width: 700px)` changing `.menu-grid` to `grid-template-columns: 1fr 1fr;`.
3. Below that, add `@media (min-width: 1000px)` changing `.menu-grid` to `grid-template-columns: repeat(3, 1fr);`.
4. Open DevTools Device Toolbar and test at 375px, 750px and 1050px.
5. Inspect `.menu-grid` in the **Styles** pane to see which `@media` block is active at each width.

**Expected:** 1 column at 375px, 2 columns at 750px, and 3 columns at 1050px. In DevTools, inactive
media queries disappear from the Styles pane until the viewport crosses their breakpoint.

---

## Module 5: Mobile-First Development

### 1. Build Up From One Lane (The One-Lane Road Analogy)

There are two ways to write responsive CSS:
- **Desktop-first:** write a multi-column layout as the base, then use `max-width` media queries to
  tear columns down and undo margins for phones.
- **Mobile-first:** write the simple single-column phone layout as the base, then use `min-width`
  media queries to add columns and extra spacing as the screen widens.

> [!NOTE]
> **The Mental Model:** Mobile-first builds up from one clear lane. You start with the simplest
> readable stack that works on any phone, then open extra lanes only where the road is wide enough.

| Approach | Base rules | Media queries | Why it matters |
| :--- | :--- | :--- | :--- |
| **Mobile-first** | Single column, small padding, stacked nav | `@media (min-width: ...)` | Less code to undo; matches how normal flow already works; serves phone users first |
| Desktop-first | Multi-column grids, wide margins | `@media (max-width: ...)` | Phones download and then override desktop layout rules |

```css
/* Mobile-first: base styles work cleanly on a 375px phone. */
.site-header {
  display: flex;
  flex-direction: column;
  gap: 12px;
  padding: 16px;
}

.site-nav {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
}

/* Tablet and up: place title and nav on opposite ends of one row. */
@media (min-width: 640px) {
  .site-header {
    flex-direction: row;
    justify-content: space-between;
    align-items: center;
    padding: 20px 32px;
  }
}
```

### 2. Usability on Real Phones

Responsive layout is not only about moving boxes around; people tap with thumbs on small glass
screens.

- **Comfortable tap targets:** give navigation links and buttons generous padding (for example
  `padding: 10px 14px;`) so they are easy to tap without hitting the neighbour.
- **Readable forms:** on phones, stack `<label>` above `<input>` at `width: 100%;` (with
  `box-sizing: border-box;`). On wider screens, you may keep the form constrained to a comfortable
  `max-width` (around `600px`) or pair short fields side by side with Grid or Flexbox.
- **Keep HTML order meaningful:** avoid using CSS `order` to scramble visual order away from the
  HTML document order. Keyboard users pressing `Tab` and screen readers follow the HTML order, not
  the visual rearrangement.

> [!IMPORTANT]
> Preserve every Week 7 and Week 8 requirement while making your portfolio responsive: keep
> semantic landmarks (`header`, `nav`, `main`, `section`, `footer`), connected `<label>` elements,
> `alt` text on images, and visible keyboard focus.

### 🏋️ Try It Now (Drill 5)

1. Look at `.site-header` in `kitchen-layout/styles.css`. Write it mobile-first: stacked vertically
   by default (`flex-direction: column`), switching to `flex-direction: row; justify-content: space-between;`
   at `@media (min-width: 640px)`.
2. Give each link inside `.site-nav a` padding of `8px 12px` so links are easy to tap.
3. Test at 375px and 768px in DevTools, then tab through the links with the keyboard to confirm
   focus stays visible and follows the natural reading order.

**Expected:** on a 375px screen, the heading sits above a row of comfortably spaced links; at
768px, the heading and links share a single horizontal bar with no horizontal overflow.

---

## Module 6: Rookie Traps & Debugging Guide

### 1. Trace Layout Bugs Systematically

> [!NOTE]
> **The Mental Model:** When a layout breaks at one screen width, ask three questions in order:
> **Who is the container?** (Flex/Grid goes on the parent), **What is overflowing?** (inspect widths
> at 375px), and **Did the rule actually apply?** (check viewport meta and media-query order).

```mermaid
flowchart TD
    A["Viewport meta tag in head?"] --> B["Flex/Grid on the parent container?"]
    B --> C["Media query placed AFTER base rules?"]
    C --> D["Any fixed width wider than 375px?"]
    D --> E["Images have max-width: 100%?"]
    E --> F["Check DevTools Styles & Computed at 375px, 768px, 1200px"]
```

### 2. What the Browser Shows

| What you see | What happened | How to fix it |
| :--- | :--- | :--- |
| Phone shows a tiny zoomed-out desktop page | Missing `<meta name="viewport">` | Add `<meta name="viewport" content="width=device-width, initial-scale=1">` to `<head>` |
| Horizontal scrollbar at 375px | A fixed width (like `width: 600px`), unwrapping flex row, or large image overflows | Use `max-width` instead of fixed `width`, add `flex-wrap: wrap`, and add `img { max-width: 100%; height: auto; }` |
| `justify-content` does nothing | It was written on the child item instead of the parent container, or `display: flex` is missing | Put `display: flex` and `justify-content` on the **parent** |
| Items aligned the wrong way in a column flex container | `flex-direction: column` swapped main and cross axes | Use `align-items` for horizontal alignment and `justify-content` for vertical spacing in a column |
| Media query never takes effect | Placed *above* the base rule, or missing unit like `(min-width: 700)` | Move `@media` below base rules and include `px` (e.g. `(min-width: 700px)`) |
| Two cards are squashed on a phone | `grid-template-columns: 1fr 1fr` was set as the base rule | Start with `1fr` (mobile-first) and move `1fr 1fr` inside `@media (min-width: 640px)` |
| Grid/flex item stretches past its column because of a long word or URL | Default minimum size of a grid/flex item is `auto` | Add `min-width: 0;` and `overflow-wrap: break-word;` on the overflowing card or text container |
| Layout looks fine in DevTools, breaks on reopen | Edits were tested in DevTools without saving `styles.css` | Copy the working rule into `styles.css`, save, refresh and retest |

### 🏋️ Try It Now (Drill 6)

1. Intentionally move your `@media (min-width: 700px)` block **above** the base `.menu-grid` rule
   in `kitchen-layout/styles.css`. Save and inspect `.menu-grid` at 900px in DevTools.
2. Observe why the 2-column rule is crossed out in the Styles pane, then move `@media` back below
   the base rule.
3. Next, temporarily add `width: 500px;` to `.dish` and test at 375px. Find the horizontal overflow
   in DevTools, then remove the fixed width and confirm the scrollbar disappears.

**Expected:** you can spot both a source-order override (crossed-out declaration in DevTools) and a
375px horizontal overflow, fix each in `styles.css`, and confirm the repair after reloading.

---

## 🎯 Week 09 Hands-on Classroom Exercises

### Level 1 — Flex Header & Grid Cards · 15 minutes

Use your `kitchen-layout` practice folder. Complete Drills 1 and 2.

1. Make `.site-header` and `.site-nav` flexible with `display: flex`, `flex-wrap: wrap` and `gap`.
2. Align each dish title and price across one row with `.dish-header`.
3. Lay out the four dish cards using CSS Grid (`repeat(auto-fit, minmax(220px, 1fr))` and `gap`).
4. Explain to your partner why Flexbox fits `.site-nav` while Grid fits `.menu-grid`.

**Checkpoint:** resize the browser window smoothly and show both the flex bar and the grid cards
adapting without overlap. Take turns at the keyboard and save before swapping.

### Level 2 — Mobile-First Breakpoints & Overflow Audit · 20 minutes

Continue in `kitchen-layout` with Drills 3–6.

1. Confirm `<meta name="viewport" content="width=device-width, initial-scale=1">` is in `<head>`.
2. Refactor `styles.css` to be **mobile-first**: 1 column by default, 2 columns at `@media (min-width: 640px)`,
   and 3 columns (or a wider container) at `@media (min-width: 960px)`.
3. Make the header stack vertically on phones and switch to a horizontal row at `640px`.
4. Trigger and then fix one source-order bug and one 375px horizontal-overflow bug.

**Checkpoint:** open DevTools Device Toolbar and demonstrate zero horizontal scrolling at **375px**,
**768px** and **1200px**.

### Level 3 — Start Making Your Portfolio Responsive · 30 minutes

Open your own Week 8 `portfolio` folder. This starts the graded deliverable that Assignment 06
finishes.

1. Make a backup copy of your Week 8 `portfolio` folder before editing.
2. Check that `index.html`, `contact.html` and `thanks.html` all include
   `<meta name="viewport" content="width=device-width, initial-scale=1">` in `<head>`.
3. Add a fluid image rule (`img { max-width: 100%; height: auto; }`) and ensure no container uses a
   rigid pixel `width` that overflows 375px.
4. Use **Flexbox** for your header/navigation layout so links wrap cleanly on phones and sit
   neatly on wider screens.
5. Use **CSS Grid** (mobile-first: 1 column on phones, multi-column via `@media (min-width: ...)`)
   for a repeated content group such as your projects, skills or highlights section.
6. Test all three pages at **375px**, **768px** and **1200px** in DevTools, plus keyboard `Tab`
   navigation.

**Checkpoint:** show your portfolio at 375px (clean single column, no horizontal scroll) and at
1200px (deliberate multi-column layout). Assignment 06 carries the full submission and marking
requirements; this is not a worked solution.

### Shared Device or No Laptop?

On a shared laptop, keep separate portfolio folders and swap the keyboard halfway through each
level. Each learner types and explains their own CSS rules.
Without a laptop, sketch your portfolio at 375px and 1200px on paper, write out your base
mobile-first rules and `@media (min-width: ...)` rules by hand, and mark which sections use Flexbox
versus Grid. Keep that work and arrange a device turn with the tutor. Paper planning is useful
preparation; it is not evidence that the responsive site was built or tested.

### Show & Tell, Then Ship

During the 10-minute show & tell, open DevTools Device Toolbar and demonstrate your portfolio at
375px and 1200px, explaining one Flexbox rule, one Grid rule and one breakpoint choice.
During the final 10 minutes, save all files, reopen them from your folder and read Assignment 06.
Keep your portfolio locally; Git and GitHub publishing arrive in Week 11.

---

<!-- pagebreak -->

## 📚 Curated Deep-Dive References

* [MDN: Introduction to CSS layout](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/CSS_layout/Introduction) — How Flexbox and Grid fit alongside normal flow.
* [MDN: Flexbox](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/CSS_layout/Flexbox) — Axes, wrapping, alignment and flexible item sizing.
* [MDN: CSS Grid](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/CSS_layout/Grids) — Grid tracks, `fr` units, `repeat()` and `minmax()`.
* [MDN: Responsive design](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/CSS_layout/Responsive_Design) — Fluid grids, flexible media and the viewport meta tag.
* [MDN: Beginner's guide to media queries](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/CSS_layout/Media_queries) — Writing `@media` rules and choosing mobile-first breakpoints.
* [MDN: Viewport meta tag](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/meta/name/viewport) — How mobile browsers interpret `width=device-width, initial-scale=1`.

### Sources

- Programme curriculum §4, Week 09, CSS II — Layout: Flexbox, CSS Grid, responsive design, media
  queries and mobile-first development.
- Curriculum deliverable: “Make the portfolio responsive”. The private curriculum is not included.
- Technical explanations checked against the MDN references above; exercises and kitchen examples
  are original.
- Session duration follows the programme's confirmed 120-minute format.
- Links checked 2 December 2026.
