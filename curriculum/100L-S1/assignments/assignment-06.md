# Assignment 06: Make Your Portfolio Responsive

**100L · Semester 1 · Week 09: CSS II — Layout · Individual take-home · 10 points · About 2 hours**

Your portfolio already has semantic HTML, a contact form, colours, borders, spacing and a clean
single-column base layout from Week 8. Now make that same site work comfortably on every screen
size — from a narrow 375px smartphone to a 1200px laptop — using **Flexbox**, **CSS Grid**,
**media queries** and a **mobile-first** stylesheet.

You started this in Level 3 of the classroom exercises. Finish it here, test every page across
three viewport widths, and explain your layout choices in your own words.

---

## Mission Roadmap

```mermaid
flowchart TD
    T1["Task 1: Viewport & fluid base · 2 points<br/>• Viewport meta on 3 pages<br/>• Fluid widths and images<br/>• Mobile-first base styles"]
    --> T2["Task 2: Responsive Flexbox & Grid · 4 points<br/>• Flex header / navigation<br/>• Grid content section<br/>• min-width media queries"]
    --> T3["Task 3: Multi-viewport testing · 2 points<br/>• 375px, 768px and 1200px<br/>• Zero horizontal overflow<br/>• Keyboard, form and ZIP check"]
    --> T4["Task 4: Explain your layout · 2 points<br/>• Flexbox vs Grid choice<br/>• Breakpoint and cascade"]
```

---

## Before You Start

> [!IMPORTANT]
> **Your own work, unaided.** At 100L, no AI tool may write, complete, check or fix your assignment.
> Keep VS Code's AI features off. Use the class notes, linked references and your tutor.
> Discuss concepts with classmates, but type every line and write every explanation yourself.
> Do not copy a template, CSS framework or another student's stylesheet.

Back up your Week 8 `portfolio` folder before editing. Work in the original folder after making the
backup. Keep all existing content, semantic landmarks, form controls, images and your shared
stylesheet:

```text
portfolio/
├── index.html
├── contact.html
├── thanks.html
├── styles.css       updated: mobile-first responsive layout
├── hello.html       keep your earlier work
└── images/          keep existing images
```

Keep evidence files outside the `portfolio` folder. Your earlier `hello.html` may remain as it was;
the three portfolio pages (`index.html`, `contact.html`, `thanks.html`) are the responsive target.

**Missing Week 8 work?** Tell the tutor and use the Week 8 notes to restore your base `styles.css`
before adding responsive rules. Record anything still missing. On a shared device, keep separate
folders and type your own work during your keyboard turn.

---

## Task 1: Viewport Meta Tag & Fluid Mobile-First Base · 2 points

1. Confirm that `index.html`, `contact.html` and `thanks.html` each contain
   `<meta name="viewport" content="width=device-width, initial-scale=1">` inside `<head>`.
2. Keep `* { box-sizing: border-box; }` and add a fluid media rule (`img { max-width: 100%; height: auto; }`)
   in `styles.css`.
3. Write your base layout rules in `styles.css` **mobile-first**: a clean single-column layout that
   fits a 375px phone screen with readable padding, comfortable tap targets on navigation links,
   and no rigid pixel `width` that overflows small screens.

**Evidence:** in your test log, confirm that all three HTML files include the viewport meta tag and
note one fluid-sizing rule you used in `styles.css`.

> [!WARNING]
> Do not add `user-scalable=no` or `maximum-scale=1` to your viewport meta tag. Visitors who rely
> on pinch-to-zoom must still be able to zoom in on your portfolio.

---

## Task 2: Make the Portfolio Responsive · 4 points

This task carries the Week 9 curriculum deliverable:

> **“Make the portfolio responsive”.**

Use Flexbox, CSS Grid and mobile-first `@media (min-width: ...)` rules in your shared `styles.css`:

| Area | Requirement |
| :--- | :--- |
| Header & navigation (Flexbox) | Use `display: flex`, `flex-wrap: wrap` and `gap` for your header or navigation bar. On phones, stack or wrap links cleanly with comfortable tap padding; at a wider `min-width` breakpoint, arrange the header/nav into a clean horizontal bar. |
| Repeated content section (CSS Grid) | Use `display: grid` and `gap` for at least one repeated group of items (such as project cards, skills or highlights on `index.html`). Start as a single column on phones and expand to 2 or more columns on wider screens using a `min-width` media query or `repeat(auto-fit, minmax(..., 1fr))`. |
| Media queries & source order | Include at least **one** deliberate `@media (min-width: ...)` breakpoint placed *after* the base rules it enhances (two breakpoints — e.g. tablet and laptop — are welcome). Choose widths where your own content benefits. |
| Contact form & `thanks.html` | Keep `contact.html` and `thanks.html` readable and usable at every width: full-width stacked inputs on phones, comfortable maximum width on laptops, preserved `<label>` connections, recognisable radio/checkbox controls, and visible keyboard focus. |
| Existing HTML & accessibility | Preserve headings, semantic landmarks, `alt` text, natural reading/tab order (do not use CSS `order` to scramble keyboard focus), and Weeks 7–8 behaviour. |

Use what you have learned through Week 9. CSS variables, transitions, animations, JavaScript and
external CSS frameworks (such as Bootstrap or Tailwind) are not allowed here.

**Evidence:** capture readable screenshots of `index.html` at **375px** (phone) and **1200px**
(laptop), plus `contact.html` at **375px** (phone) and **1200px** (laptop). Screenshots alone do
not replace the saved source files.

> [!CAUTION]
> Use made-up form entries for all tests and screenshots. This local demonstration does not send a
> message to a real inbox. Do not enter sensitive personal information.

---

## Task 3: Test Across Viewports & Portable ZIP · 2 points

Create a test log with these columns: **test · expected result · observed result · fix and retest**.
Record any failure honestly, fix it in `styles.css` or HTML, and retest.

| Test | What to do and record |
| :--- | :--- |
| Phone width (375px) | Open DevTools Device Toolbar at 375px on `index.html`, `contact.html` and `thanks.html`. Check for **zero horizontal overflow**, readable text, tappable nav links and stacked form inputs. |
| Tablet width (768px) | Resize to 768px on all three pages. Confirm your first breakpoint activates cleanly and cards/navigation adapt without awkward wrapping or overlap. |
| Laptop width (1200px) | Resize to 1200px on all three pages. Confirm multi-column Grid layout, horizontal Flex header/nav, and a comfortable maximum content width. |
| Keyboard, form & ZIP | Tab through links and form controls at 375px and 1200px to confirm visible focus and logical order. Submit valid invented form data to reach `thanks.html`. ZIP `portfolio/`, extract it to a new temporary folder, open the extracted `index.html`, and confirm styles and images still load. |

**Evidence:** include the four-row test log in your evidence PDF, along with any fix you made after
spotting an overflow or breakpoint bug. Do not claim a test you did not run.

---

## Task 4: Explain Your Layout · 2 points

Write brief answers in your own words, referring directly to the selectors and values in your own
`styles.css`:

1. **Flexbox vs CSS Grid:** name one selector where you used Flexbox and one selector where you
   used CSS Grid. Explain why each tool suited that part of your portfolio.
2. **Mobile-first breakpoint:** quote one `@media (min-width: ...)` rule from your stylesheet.
   Explain why you chose that pixel width and why that rule sits *below* your base styles in
   `styles.css`.
3. **Overflow prevention:** describe one layout choice you made (or one bug you fixed) to prevent
   horizontal scrolling at 375px.

---

## Rookie Traps to Avoid

| Trap | Check |
| :--- | :--- |
| Phone preview shrinks the whole site | Did you add `<meta name="viewport" content="width=device-width, initial-scale=1">` to all three HTML files? |
| Sideways scrollbar appears at 375px | Is any element using a fixed `width` wider than 375px, an unwrapping flex row, or an image missing `max-width: 100%`? |
| Media query never activates | Is `@media (min-width: ...)` placed *after* the base rule, with `px` included? |
| `justify-content` has no effect | Is `display: flex` on the **parent** container, not on the child item? |
| Cards look squashed on a phone | Did you start with 1 column in the base rule and add 2+ columns inside `@media (min-width: ...)`? |
| Extracted ZIP loses CSS or images | Are all links relative, and are `styles.css` and `images/` inside the zipped `portfolio` folder? |

---

## Submit

Submit on **Google Classroom**, under **Assignment 06 — Make Your Portfolio Responsive**.
Use the due date set there by your tutor; this brief does not set a new deadline.

1. ZIP the complete `portfolio` folder, including `index.html`, `contact.html`, `thanks.html`,
   `styles.css`, `hello.html` and `images/`. Name it `assignment-06-<surname>-<firstname>.zip`.
2. Make one evidence PDF named `assignment-06-<surname>-<firstname>-evidence.pdf`, containing:
   - Task 1's viewport meta confirmation and fluid-sizing note.
   - Task 2's four screenshots (`index.html` at 375px & 1200px; `contact.html` at 375px & 1200px).
   - Task 3's four-test log, including any fixes and retests.
   - Task 4's three written explanations.
3. Attach both files and click **Turn in**. Keep your working folder for Week 10.

If you cannot make a PDF, submit a plain text file for the log and explanations plus numbered
screenshots: `assignment-06-<surname>-<firstname>-evidence.txt` and
`assignment-06-<surname>-<firstname>-01.png`, `-02.png`, and so on (JPG is also accepted).

> [!NOTE]
> **No internet?** Save the work locally and hand it to your tutor by USB, or hand in your paper
> sketches and written notes. Ask the tutor to record receipt and arrange uploading when connected.
> If you had no working device, state what remains unbuilt or untested and arrange a device turn.
> Paper sketches do not count as a completed responsive website.

---

## Marking · 10 points

| Criterion | Points | What earns the points |
| :--- | :--- | :--- |
| 1. Viewport & fluid base | 2 | All three pages include the viewport meta tag (1). Mobile-first base styles use `border-box`, fluid widths and `max-width: 100%` on images with no rigid desktop width overflowing 375px (1). |
| 2. Responsive layout | 4 | Flexbox header/navigation wraps cleanly on phones and aligns horizontally on wider screens (1). CSS Grid arranges a repeated content section from 1 column on phones to 2+ columns on wider screens (1). At least one mobile-first `@media (min-width: ...)` rule is placed in valid cascade order (1). Contact form, `thanks.html`, semantic HTML, keyboard focus and natural tab order are preserved (1). |
| 3. Testing & evidence | 2 | 375px, 768px and 1200px tests confirm zero horizontal overflow, supported by the four required screenshots (1). Keyboard, form submission and extracted-ZIP checks are logged honestly with fixes/retests where needed (1). |
| 4. Explanations | 2 | Clear, accurate explanation of Flexbox vs Grid choices in the student's own stylesheet (1). Accurate explanation of the chosen `min-width` breakpoint, source order and overflow prevention (1). |
| **Total** | **10** | |

These are assignment points, not a change to the programme's assessment weights.
Be ready to explain your own code. Work you cannot explain earns no marks for the affected
criterion. Tell the tutor about a device problem before the Classroom deadline; affected criteria
stay pending until you have had a fair turn on a working machine.

---

<!-- pagebreak -->

## 📚 References

* [Week 09 class notes](../week-09/class-notes.md) — The six modules, ungraded drills and debugging guide.
* [MDN: Flexbox](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/CSS_layout/Flexbox) — Flex containers, axes, wrapping and alignment.
* [MDN: CSS Grid](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/CSS_layout/Grids) — Grid tracks, `fr` units, `repeat()` and `minmax()`.
* [MDN: Responsive design](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/CSS_layout/Responsive_Design) — Fluid grids, flexible media and viewport setup.
* [MDN: Beginner's guide to media queries](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/CSS_layout/Media_queries) — Conditional `@media` rules and mobile-first breakpoints.

### Sources

- Programme curriculum §4, Week 09: CSS II — Layout. Exact deliverable quoted in Task 2.
- Original assignment; technical requirements checked against the references above.
- Links checked 2 December 2026. Local class-notes link accompanies this material; its PDF sits beside it.
