# Assignment 05: Give Your Portfolio a Visual Foundation

**100L · Semester 1 · Week 08: CSS I — Fundamentals · Individual take-home · 10 points · About 2 hours**

Your portfolio already has content, page landmarks and a contact form. Give its main pages a
consistent appearance using one shared stylesheet. Choose colours and spacing that make your work
easy to read, and keep the HTML behaviour you built in Week 7.

You started this in Level 3 of the classroom exercises. Finish it here, test the saved files and
explain your choices. Use CSS fundamentals and the browser's normal page flow.

---

## Mission Roadmap

```mermaid
flowchart TD
    T1["Task 1: Connect shared CSS · 2 points<br/>• One stylesheet<br/>• Three linked pages"]
    --> T2["Task 2: Style the base layout · 4 points<br/>• Readable surfaces<br/>• Selectors and spacing<br/>• Width and box-sizing"]
    --> T3["Task 3: Test the saved site · 2 points<br/>• Shared change<br/>• Keyboard and sizing<br/>• Reopen from the ZIP"]
    --> T4["Task 4: Explain your CSS · 2 points<br/>• A winning rule<br/>• A measured box"]
```

---

## Before You Start

> [!IMPORTANT]
> **Your own work, unaided.** At 100L, no AI tool may write, complete, check or fix your assignment.
> Keep VS Code's AI features off. Use the class notes, linked references and your tutor.
> Discuss concepts with classmates, but type every line and write every explanation yourself.
> Do not copy a template or another student's stylesheet.

Back up your Week 7 `portfolio` folder before editing. Work in the original folder after making the
backup. Keep all existing content and assets; add a shared stylesheet:

```text
portfolio/
├── index.html
├── contact.html
├── thanks.html
├── styles.css       new: shared by these three pages
├── hello.html       keep your earlier work
└── images/          keep existing images
```

Keep evidence outside the website folder. Your earlier `hello.html` may remain as it was;
the three pages above are the styling target.

**Missing Week 7 work?** Tell the tutor and use the Week 7 notes to restore your own page structure
and contact form. Record anything still missing. On a shared device, use separate folders and type
your own work during your keyboard turn.

---

## Task 1: Connect Shared CSS · 2 points

1. Create `styles.css` alongside the three HTML pages.
2. Link it correctly from each page's `head`.
3. Keep your new appearance rules in that shared file. Remove competing inline or internal
   experiments from the three pages once you have moved the chosen rules into the stylesheet.
4. Use at least one type selector and one reusable class selector. Give the reusable class to
   at least two appropriate elements; you choose the class name and purpose.

**Evidence:** in your test log, name the stylesheet and the three pages that load it.
Point to one class name in your HTML and the matching selector in CSS.

> [!WARNING]
> A page that only works on your laptop's original file path is not a portable site.
> Use relative paths and include the stylesheet in the submitted folder.

---

## Task 2: Style the Portfolio's Base Layout · 4 points

This task carries the Week 8 curriculum deliverable:

> **“Style the portfolio's base layout”.**

Choose the design yourself. A clear single-column layout is enough.

| Area | Requirement |
| :--- | :--- |
| Text and surfaces | Choose readable text and background colours. Apply a consistent treatment across the three pages. Retain descriptive, recognisable links. |
| Grouping | Give at least one reusable content group a visible border and deliberate background. Use the same class for repeated groups. |
| Inside and outside space | Use padding to separate content from borders, and margins to separate neighbouring regions. Choose at least two deliberate spacing values. |
| Sizing | Set an explicit box-sizing policy. Constrain the main content width sensibly, and let text regions grow in height when their content wraps. |
| Existing HTML | Preserve headings, landmarks, images and alt text, navigation, connected labels, names and validation rules. |
| Contact form | Keep controls readable and usable. Leave radio buttons and checkboxes recognisable, and keep keyboard focus visible. |

Use what you have learned through Week 8. Flexbox, Grid, media queries, animation, JavaScript and
CSS frameworks are not required. You are not being marked on a multi-column or fully responsive design.

**Evidence:** take one readable screenshot of each of `index.html`, `contact.html` and `thanks.html`
after saving and refreshing. Screenshots alone do not replace the source files.

> [!CAUTION]
> Use made-up form entries for all tests and screenshots. This local demonstration does not send
> a message to a real inbox. Do not enter sensitive personal information.

---

## Task 3: Test the Saved Site · 2 points

Make a test log with these columns: **test · expected result · observed result · fix and retest**.
Record failures honestly and retest after a fix.

| Test | What to do and record |
| :--- | :--- |
| Shared stylesheet | Temporarily change one shared colour or spacing rule. Save and refresh all three pages. Record the change you see on each, then restore your chosen value. |
| Keyboard and form | Use Tab and Shift+Tab to move through navigation and form controls. Record whether focus remains visible and each label still works. Attempt an empty required submission, then a valid submission using invented values. Check that `thanks.html` opens. |
| Wrapping and size | Narrow the browser window, then return it to its earlier width. Record whether text grows naturally, content runs outside a box, or anything becomes hidden. Fix basic sizing problems; a complete Week 9 responsive layout is not required. |
| Portable files | ZIP the portfolio, extract it into a different temporary folder and open the extracted `index.html`. Follow the contact link and test the form again. Confirm styles and local images still load. |

**Evidence:** include the log and one extra screenshot of a visible keyboard focus indicator on a
link or form control. If your system cannot capture it, describe which control had focus and show
it live to the tutor. Do not claim a test you could not run.

Browser inspection changes are temporary. Make any intended fix in your saved source file too.

---

## Task 4: Explain Your CSS · 2 points

Write brief answers in your own words. Refer to the actual selectors and values in your files.

1. **One winning rule:** choose an element and a property. Identify a rule that sets it. Explain
   how it wins over another matching rule, or over an inherited value. If you have no conflict,
   try one temporarily, describe the result and remove the experiment before submitting.
2. **One measured box:** choose a section or card. Record its `box-sizing`, content width, left
   and right padding, and left and right border widths from browser inspection. Calculate its
   border-to-border width and compare it with the displayed box. Explain where its margin sits.
3. **One spacing decision:** describe one place you used padding and one place you used margin.
   Explain why each belongs inside or outside the border.

**Evidence:** include one screenshot of the browser's box diagram for your measured element.
Small fractional differences from rounding can be noted. Do not replace your own measurement with
numbers copied from the practice kitchen example.

---

## Rookie Traps to Avoid

| Trap | Check |
| :--- | :--- |
| The CSS works on only one page | Is the same stylesheet linked correctly from all three heads? |
| A class rule does not apply | Does the HTML class match the name after the CSS dot? |
| Borders touch the words | Did you change padding, rather than margin? |
| A full-width input spills outside its container | What does its box-sizing include? Are there outside margins too? |
| A long message overlaps the next region | Did you fix a height that should grow with content? |
| The ZIP loses the styling | Is `styles.css` included, with a relative link and matching filename? |

---

## Submit

Submit on **Google Classroom**, under **Assignment 05 — Give Your Portfolio a Visual Foundation**.
Use the due date set there by your tutor; this brief does not set a new deadline.

1. ZIP the complete `portfolio` folder, including all existing pages and images plus `styles.css`.
   Name it `assignment-05-<surname>-<firstname>.zip`.
2. Make one evidence PDF named `assignment-05-<surname>-<firstname>-evidence.pdf`, containing:
   - Task 1's stylesheet and selector notes.
   - The three styled-page screenshots and the keyboard-focus screenshot or live-demo note.
   - Task 3's four-test log, including fixes and retests.
   - Task 4's three explanations and measured-box screenshot.
3. Attach both files and click **Turn in**. Keep your working folder for Week 9.

If you cannot make a PDF, submit a text file for the log and explanations and numbered images:
`assignment-05-<surname>-<firstname>-evidence.txt` and
`assignment-05-<surname>-<firstname>-01.png`, `-02.png`, and so on. JPG images are also accepted.

> [!NOTE]
> **No internet?** Save the work locally and give it to your tutor by USB, or hand in your paper
> planning and test notes. Ask the tutor to record receipt and arrange uploading when connected.
> If you had no working device, say what remains unbuilt or untested and arrange a device turn.
> Paper planning does not count as a completed website.

---

## Marking · 10 points

| Criterion | Points | What earns the points |
| :--- | :--- | :--- |
| 1. Shared CSS | 2 | All three pages load one external stylesheet through portable paths (1). Type and reusable class selectors target the intended elements, without competing inline/internal experiments (1). |
| 2. Base layout | 4 | Consistent readable colours and content grouping, including a border/background treatment (1). Deliberate padding and margin (1). Explicit box-sizing, sensible content-width limits and growing text regions (1). Existing HTML and form behaviour preserved, with visible keyboard focus (1). |
| 3. Testing | 2 | Shared-style and keyboard/form tests have expected and observed results (1). Wrapping and extracted-ZIP tests are recorded with fixes/retests where needed (1). Required visual evidence supports the log. |
| 4. Explanations | 2 | A correct explanation of the chosen winning rule and inside/outside spacing (1). A measured box calculation consistent with the source and browser evidence (1). |
| **Total** | **10** | |

These are assignment points, not a change to the programme's assessment weights.
Be ready to explain your own code. Work you cannot explain earns no marks for the affected criterion.
Tell the tutor about a device problem before the Classroom deadline; affected criteria stay pending
until you have had a fair turn on a working machine.

---

<!-- pagebreak -->

## 📚 References

* [Week 08 class notes](../week-08/class-notes.md) — The modules, ungraded drills and box calculations.
* [MDN: Getting started with CSS](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics/Getting_started) — Linking CSS and writing rules.
* [MDN: Basic CSS selectors](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics/Basic_selectors) — Choosing the right elements.
* [MDN: The box model](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics/Box_model) — Checking your width calculation.
* [MDN: Sizing items in CSS](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics/Sizing) — Width limits and content-driven height.

### Sources

- Programme curriculum §4, Week 08: CSS I — Fundamentals. Exact deliverable quoted in Task 2.
- Original assignment; technical requirements checked against the references above.
- Links checked 25 November 2026. Local class-notes link accompanies this material; its PDF sits beside it.
