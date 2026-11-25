# Week 08 Pre-read: CSS I — Fundamentals

**100L · Semester 1 · Week 08 · Pre-read · 35–45 minutes outside class**

Your HTML gives a page meaning. This week you will add CSS rules to choose its colours, borders,
spacing and base layout. Begin by learning how a rule reaches the right element and where space
sits around content.

Bring your Week 7 `portfolio` folder, these notes and something to write with. A laptop is helpful;
every pre-class task below can also be done on paper. No installation or account is needed.

---

## Pedagogical Roadmap

```mermaid
flowchart TD
    M1["Module 1: Connect the stylesheet — READ NOW<br/>• Rule anatomy<br/>• Three CSS locations<br/>• File paths"]
    --> M2["Module 2: Select the right elements — READ NOW<br/>• Type, class, ID<br/>• Groups and descendants<br/>• Conflicts in class"]
    --> M3["Module 3: Colour and surfaces — IN CLASS<br/>• Colour values<br/>• Backgrounds<br/>• Borders"]
    --> M4["Module 4: The box model — READ NOW<br/>• Content and padding<br/>• Border and margin<br/>• Measurement in class"]
    --> M5["Module 5: Size the base layout — IN CLASS<br/>• box-sizing<br/>• Width and height<br/>• Normal flow"]
    --> M6["Module 6: Rookie traps — IN CLASS<br/>• Inspect rules<br/>• Repair mistakes<br/>• Retest"]
```

---

## Module 1: Connect the Stylesheet

### 1. Keep Meaning; Change Appearance

A price paragraph remains a paragraph when its colour changes.
HTML describes its meaning and place in the page. **CSS**, Cascading Style Sheets, describes
how it should look. A **stylesheet** is a collection of these appearance rules.

> [!NOTE]
> **The Mental Model:** HTML labels the kitchen's parts; CSS supplies the paint and spacing plan.
> Painting a sign does not change the words it needs to communicate.

```css
/* All paragraphs get dark green text. */
p {
  color: darkgreen;
}
```

Read this as “choose each `p`; set its text colour to dark green.”
`p` is a **selector**, `color` a **property**, and `darkgreen` a **value**.
`color: darkgreen;` is one **declaration**. Curly braces hold the declarations together.

### 2. Where the Rules Live

| Location | Small example | Scope of reuse |
| :--- | :--- | :--- |
| Inline: HTML attribute | `<p style="color: darkgreen;">Lunch</p>` | That element |
| Internal: in the HTML head | `<style>p { color: darkgreen; }</style>` | That page |
| External: separate CSS file | `<link rel="stylesheet" href="styles.css">` | Every page that links it |

For external CSS, put the `link` in the HTML `head` and the rule in `styles.css`.
The stylesheet contains no `<style>` tags.

```mermaid
flowchart LR
    H["menu.html: link in head"] -->|"href = styles.css"| C["styles.css: the rules"]
    H --> B["Browser combines meaning and appearance"]
    C --> B
```

### Read with a question · 10 minutes

Open [MDN: Getting started with CSS](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics/Getting_started).
Read **Adding CSS to our document** and **Styling HTML elements**. Stop before **Adding a class**;
we cover that below. You can read the examples without doing the whole MDN exercise.

**Question:** if two HTML pages should share the same colours, why is a separate CSS file useful?
No internet? Read the matching summary near the end of this pre-read.

---

## Module 2: Select the Right Elements

### 1. Pick a Group Without Repainting Everything

Mama Titi's menu has two prices and a collection note. All three may be paragraphs.
If only the prices should be green, `p` chooses too much.

> [!NOTE]
> **The Mental Model:** The selector is the address on an instruction. Choose every element of
> a type, a reusable named group, or one uniquely named element.

```html
<p class="price">Jollof: ₦1,500</p>
<p class="price">Beans and plantain: ₦700</p>
<p id="collection">Pick up by the faculty building.</p>
```

```css
.price { color: darkgreen; }
```

The class selector matches both prices. It does not match the collection paragraph.
The dot goes in CSS; the class value in HTML is `price`, with no dot.

| Selector | Which elements in this example? |
| :--- | :--- |
| `p` | All three paragraphs |
| `.price` | The two prices |
| `#collection` | The collection note |

A class can be reused. Each ID should occur only once within a page.

### 2. Grouping Is Not Nesting

`h1, h2` selects both heading types. `article p` selects paragraphs inside articles.
The comma means “or”; the space means “inside”.

```mermaid
flowchart TD
    A["article"] --> P["p.price: article p matches"]
    B["footer"] --> N["p: article p does not match"]
```

When two valid rules target the same property, the browser decides which wins.
In class we will compare selector specificity and order. “The last rule always wins” is not enough.

### Read with a question · 10 minutes

Open [MDN: Basic CSS selectors](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics/Basic_selectors).
Read the sections on **Type selectors**, **Class selectors** and **ID selectors**.
Stop after the ID examples; skip any linked advanced exercises for now.

**Question:** why is `.price` a better reusable choice than giving every price the same ID?

---

## Module 4: The Box Model

### 1. Which Side of the Border Needs Space?

Text can touch the edge of a card even when there is plenty of space between that card and the next.
Inside space and outside space solve different problems.

> [!NOTE]
> **The Mental Model:** Content is the food; padding is spare room inside the takeaway container;
> the border is its wall; margin is room left outside on the table.

```mermaid
flowchart TD
    M["Margin: outside the border"] --> B["Border: the edge"]
    B --> P["Padding: inside the border"]
    P --> C["Content: words or an image"]
```

```css
.price {
  padding: 12px;
  border: 2px solid darkgreen;
  margin-bottom: 16px;
}
```

The words get 12 CSS pixels of space on every side inside a 2px solid border.
The paragraph gets 16px of margin below the border. A CSS pixel is a browser unit of measurement.

### 2. Make a Prediction

If the words touch the border, change **padding**.
If two cards touch each other, investigate **margin**.
The background paints the content and padding, but not the margin.
We will measure how padding and borders affect width in class.

### Read with a question · 10 minutes

Open [MDN: The box model](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics/Box_model).
Jump to **What is the CSS box model?** and read **Parts of a box**.
Stop before **The standard CSS box model**; leave calculations and advanced layout examples for class.

**Question:** which layer increases if the words need more breathing room inside their border?

---

## 🏋️ Warm-up Drill · 5–10 minutes

Use paper or a plain text file. Bring your attempt; it is ungraded.

1. Write **meaning** or **appearance** beside each change:
   - Giving a name input a connected label.
   - Changing a card's background to pale yellow.
   - Marking the page's main region with `main`.
   - Adding space between a heading and a paragraph.
2. Copy `.price { color: darkgreen; }`. Label selector, property and value.
3. Using Module 2's HTML, circle the elements that `.price` matches.
4. Draw a box with content, padding, border and margin labelled.
5. Write one question about a rule or measurement you do not yet understand.

Do not style the whole portfolio before class. Keep its Week 7 files ready.

---

## No Internet?

These summaries are enough to prepare; the links provide extra examples when you have access.

| Reading | Offline summary |
| :--- | :--- |
| Getting started | A CSS rule chooses elements, then gives property/value declarations inside braces. Link a shared stylesheet from the HTML head. Save both files before refreshing. |
| Basic selectors | `p` selects by type, `.price` by class and `#collection` by unique ID. Class names in HTML do not include the selector's dot. |
| The box model | Content sits inside padding, then border, then outside margin. Use padding to move words away from their border. |

A local HTML page can load a local stylesheet without internet. If you only have a phone or paper,
complete the warm-up there and arrange a laptop turn in class.

## ✅ Ready Check

- [ ] I can name the selector, property and value in a small rule.
- [ ] I know where an external stylesheet link belongs.
- [ ] I can distinguish a type, class and ID selector.
- [ ] I can point to inside and outside space on my box drawing.
- [ ] My Week 7 portfolio is saved, or I have told the tutor that I need to catch up.
- [ ] I have my warm-up attempt and one question ready.

## 📚 References

* [MDN: Getting started with CSS](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics/Getting_started) — Rule anatomy and linking stylesheets.
* [MDN: Basic CSS selectors](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics/Basic_selectors) — Matching elements by type, class and ID.
* [MDN: The box model](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics/Box_model) — Content, padding, borders and margins.

### Sources

- Programme curriculum §4, Week 08: CSS I — Fundamentals. Preparation supports the deliverable
  “Style the portfolio's base layout”. The private curriculum is not reproduced.
- Original warm-up and kitchen examples; technical explanations checked against the references above.
- Links checked 25 November 2026.
