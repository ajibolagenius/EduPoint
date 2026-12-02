# Week 09 Pre-read: CSS II — Layout

**100L · Semester 1 · Week 09 · Pre-read · 35–45 minutes outside class**

In Week 8 you gave your portfolio colours, borders, padding, margins and a readable single column.
This week you will arrange elements side by side with **Flexbox** and **CSS Grid**, and adapt your
layout cleanly from a narrow phone screen to a wide laptop screen using **responsive design**,
**media queries** and a **mobile-first** workflow.

Bring your Week 8 `portfolio` folder, these notes and something to write with. A laptop is helpful;
every pre-class task below can also be done on paper. No installation or account is needed.

---

## Pedagogical Roadmap

```mermaid
flowchart TD
    M1["Module 1: Flexbox (1D layout) — READ NOW<br/>• Flex container and items<br/>• Main axis and wrapping<br/>• Alignment and gap"]
    --> M2["Module 2: CSS Grid (2D layout) — READ NOW<br/>• Grid rows and columns<br/>• fr tracks and repeat()<br/>• Flexbox vs Grid"]
    --> M3["Module 3: Responsive foundations — READ NOW<br/>• Viewport meta tag<br/>• Fluid widths and images<br/>• Testing screen widths"]
    --> M4["Module 4: Media queries — IN CLASS<br/>• Conditional CSS rules<br/>• Content-driven breakpoints<br/>• Source order and cascade"]
    --> M5["Module 5: Mobile-first workflow — IN CLASS<br/>• Base styles for phones<br/>• Enhancing with min-width<br/>• Touch and form usability"]
    --> M6["Module 6: Rookie traps — IN CLASS<br/>• Fix horizontal overflow<br/>• Trace axis and order bugs<br/>• Retest across viewports"]
```

---

## Module 1: Flexbox (One-Dimensional Layout)

### 1. Lining Items Up Along One Axis

In normal flow, block elements such as `<article>` or `<li>` stack vertically, one below the next.
When you want navigation links in a horizontal bar or a dish name and its price on opposite ends of
one row, normal flow alone is not enough. **Flexbox** (Flexible Box Layout) arranges a container's
direct children along one direction at a time: a **row** or a **column**.

> [!NOTE]
> **The Mental Model:** Think of a canteen serving counter. A flex container is the counter; its
> direct children are the trays. You decide whether the trays line up across or stack down, how
> much gap sits between them, and where extra space goes.

```html
<nav class="site-nav">
  <a href="index.html">Home</a>
  <a href="menu.html">Menu</a>
  <a href="contact.html">Order</a>
</nav>
```

```css
.site-nav {
  display: flex;
  flex-wrap: wrap;
  gap: 16px;
}
```

`display: flex;` turns `.site-nav` into a **flex container** and its direct links into **flex items**.
`gap: 16px;` puts clean space *between* items without adding extra margin to the outer edges.
`flex-wrap: wrap;` lets items move onto a second line on narrow screens instead of overflowing.

```mermaid
flowchart LR
    C["Flex container: display: flex"] --> I1["Item 1: Home"]
    C --> I2["Item 2: Menu"]
    C --> I3["Item 3: Order"]
```

### Read with a question · 10 minutes

Open [MDN: Flexbox](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/CSS_layout/Flexbox).
Read **Why Flexbox?**, **Specifying what elements to lay out as flexible boxes**, and **The flex model**.
Stop before **Flexible sizing of flex items**; we will practise wrapping and alignment in class.

**Question:** when you write `display: flex;` on a `<nav>`, which elements become flex items — the
`<nav>` itself, its direct children, or every element nested anywhere inside it?
No internet? Read the matching summary near the end of this pre-read.

---

## Module 2: CSS Grid (Two-Dimensional Layout)

### 1. Controlling Rows and Columns Together

Flexbox is built for one dimension at a time. When Mama Titi displays four dish cards in neat rows
*and* aligned columns, **CSS Grid** lets you define the column tracks on the container and place
cards automatically into cells.

> [!NOTE]
> **The Mental Model:** Flexbox is a single shelf; CSS Grid is a canteen seating plan with rows and
> columns drawn on the floor. Every card snaps neatly into its cell so edges line up both across
> and down.

```css
.menu-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 20px;
}
```

The `fr` unit stands for a **fraction** of the available space in the grid container. Writing
`1fr 1fr` creates two equal columns that grow and shrink with the container.

| Tool | Best for | Example |
| :--- | :--- | :--- |
| **Flexbox** | One row or one column of items | Navigation bar, price row, button group |
| **CSS Grid** | Rows and columns aligned together | Menu card grid, portfolio project gallery |

### Read with a question · 10 minutes

Open [MDN: CSS Grid](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/CSS_layout/Grids).
Read **What is grid layout?**, **Creating your grid in CSS**, and **Flexible grids with the fr unit**.
Stop before **Line-based placement**; we will focus on automatic tracks and responsive grids in class.

**Question:** why is `grid-template-columns: 1fr 1fr;` usually safer than `grid-template-columns: 400px 400px;`?

---

## Module 3: Responsive Design Foundations

### 1. Designing for Every Screen Width

Most students on campus open websites on a phone first, not a 1440px laptop. If a page assumes a
fixed `800px` width, a 375px phone either zooms the whole page out until text is tiny or forces
sideways scrolling. **Responsive web design** makes one HTML document adapt cleanly to any viewport
width.

> [!NOTE]
> **The Mental Model:** Good layout behaves like water in a container: it fills a wide bowl into
> columns and pours cleanly into a narrow cup as a single column, without spilling over the rim.

Every responsive HTML page needs this tag inside `<head>`:

```html
<meta name="viewport" content="width=device-width, initial-scale=1">
```

Without it, mobile browsers pretend the screen is roughly 980px wide and shrink the entire page
down. We also keep images fluid so they never poke past their parent box:

```css
img {
  max-width: 100%;
  height: auto;
}
```

### Read with a question · 10 minutes

Open [MDN: Responsive design](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/CSS_layout/Responsive_Design).
Read **Responsive design** through **The viewport meta tag**. Stop before **Summary**; we will
write media queries and mobile-first rules together in class.

**Question:** what happens on a smartphone if you forget `<meta name="viewport" content="width=device-width, initial-scale=1">`?

---

## 🏋️ Warm-up Drill · 5–10 minutes

Use paper or a plain text file. Bring your attempt; it is ungraded.

1. Write **Flexbox** or **CSS Grid** beside each layout need:
   - Putting three navigation links on one horizontal row with even gaps.
   - Displaying six portfolio project cards in a two-column, three-row layout.
   - Putting a dish name on the left and its price on the right of the same line.
   - Creating a gallery where cards line up both horizontally and vertically.
2. Sketch your own portfolio homepage twice: once on a narrow phone rectangle (1 column) and once
   on a wide laptop rectangle (2 columns for projects or sections).
3. Copy `<meta name="viewport" content="width=device-width, initial-scale=1">` and write one
   sentence explaining which HTML section it belongs in.
4. Write one question about Flexbox, Grid or mobile layouts that you want answered in class.

Do not rewrite your whole portfolio CSS before class. Keep your Week 8 `portfolio` folder ready.

---

## No Internet?

These summaries are enough to prepare; the links provide extra examples when you have access.

| Reading | Offline summary |
| :--- | :--- |
| Flexbox | `display: flex` on a parent turns its direct children into flex items along a main axis (row by default). Use `gap` for spacing between items and `flex-wrap: wrap` so items wrap on narrow screens. |
| CSS Grid | `display: grid` creates a two-dimensional layout. `grid-template-columns: 1fr 1fr` splits available space into two equal flexible columns; `gap` separates rows and columns. |
| Responsive design | Add `<meta name="viewport" content="width=device-width, initial-scale=1">` in `<head>` so phones use their real width. Avoid fixed pixel widths that overflow small screens, and keep images fluid with `max-width: 100%; height: auto;`. |

All CSS layout code runs offline in any local browser. If you only have a phone or paper, complete
the warm-up sketches there and arrange a laptop turn in class.

## ✅ Ready Check

- [ ] I can tell the difference between a flex container and its flex items.
- [ ] I know when to reach for Flexbox (1D) versus CSS Grid (2D).
- [ ] I know what `1fr` means in `grid-template-columns`.
- [ ] I know where `<meta name="viewport" ...>` goes and why phones need it.
- [ ] My Week 8 `portfolio` folder (HTML pages + `styles.css`) is saved and ready.
- [ ] I have my two portfolio sketches and one question ready.

## 📚 References

* [MDN: Flexbox](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/CSS_layout/Flexbox) — One-dimensional flex containers, axes and wrapping.
* [MDN: CSS Grid](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/CSS_layout/Grids) — Two-dimensional grids and flexible `fr` tracks.
* [MDN: Responsive design](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/CSS_layout/Responsive_Design) — Fluid layouts and the viewport meta tag.

### Sources

- Programme curriculum §4, Week 09: CSS II — Layout. Preparation supports the deliverable
  “Make the portfolio responsive”. The private curriculum is not reproduced.
- Original warm-up and kitchen examples; technical explanations checked against the references above.
- Links checked 2 December 2026.
