# Week 08: CSS I — Fundamentals

**100L · Semester 1 · Week 08 · Class notes · 120-minute class**

Your portfolio already has headings, links, page landmarks and a labelled contact form.
Those HTML choices tell the browser what the content means. Keep them.

The browser currently chooses most of the appearance. Your sections run together, and your
pages do not yet share a deliberate colour scheme or spacing system.

This week you write rules for that appearance using **CSS**, Cascading Style Sheets.
You will practise on Mama Titi's Kitchen, then style your own portfolio's base layout.
The examples below are ungraded practice. Your portfolio choices are your own.

---

## Pedagogical Roadmap

```mermaid
flowchart TD
    M1["Module 1: Connect the stylesheet<br/>• Rules and declarations<br/>• Inline, internal, external<br/>• Paths and save-refresh"]
    --> M2["Module 2: Select the right elements<br/>• Type, class, ID<br/>• Groups and descendants<br/>• Conflicts and inheritance"]
    --> M3["Module 3: Colour and surfaces<br/>• Named, hex and RGB colours<br/>• Backgrounds and borders<br/>• Readable choices"]
    --> M4["Module 4: The box model<br/>• Content, padding, border, margin<br/>• Shorthand order<br/>• Measure the outside width"]
    --> M5["Module 5: Size the base layout<br/>• content-box and border-box<br/>• Width, height and limits<br/>• Normal flow and form controls"]
    --> M6["Module 6: Rookie traps<br/>• Trace the failed rule<br/>• Inspect real styles<br/>• Save, refresh and retest"]
```

### Your two-hour route

| Part | Minutes | What you do |
| :--- | :--- | :--- |
| Warm-up | 10 | Sort changes into meaning or appearance; predict one rule |
| Guided modules | 25 | Predict, watch a short change, then explain the result |
| Hands-on exercises | 65 | Level 1: 15 minutes; Level 2: 20; Level 3: 30 |
| Show & tell | 10 | Show one spacing choice and explain one winning rule |
| Ship | 10 | Save, reopen your files, and read Assignment 05 |
| **Total** | **120** | Transitions and saving are included |

The notes explain more than we can demonstrate live. Use them again during the exercises.
The pre-read and take-home assignment happen outside these two hours.

---

## Module 1: Connect the Stylesheet

### 1. Meaning and Appearance (The Sign and Paint Analogy)

A canteen sign can say **Menu** whether it is painted green or blue.
The word's job stays the same when its colour changes.
HTML gives content its job; CSS changes its presentation.

> [!NOTE]
> **The Mental Model:** HTML labels the parts of the kitchen. CSS is the paint and spacing plan.
> Changing the paint must not remove the labels people need to find their way around.

```mermaid
flowchart LR
    HTML["HTML: content and meaning"] --> B["Browser"]
    CSS["CSS: appearance rules"] --> B
    B --> P["Rendered page"]
```

A **stylesheet** is a collection of CSS rules.
The browser also has its own default stylesheet: this is why an unstyled heading is already large.
CSS does not require JavaScript, an account, or an internet connection to work with local files.

### 2. Read a Rule Before Writing One

```css
/* Make every level-one heading green. */
h1 {
  color: darkgreen;
}
```

| Piece | Name | What it does |
| :--- | :--- | :--- |
| `h1` | Selector | Chooses the elements the rule applies to |
| `{ ... }` | Declaration block | Holds the changes for those elements |
| `color` | Property | Names the feature to change |
| `darkgreen` | Value | Says what that feature should become |
| `color: darkgreen;` | Declaration | One property and its value |

The colon separates property from value. The semicolon ends a declaration.
Use a semicolon on every declaration, including the last one.
CSS comments begin with `/*` and end with `*/`; HTML comments use a different form.

```css
/* 🔴 Wrong: an equals sign is not a CSS colon. */
h1 { color = darkgreen; }

/* 🟢 Right: property, colon, value, semicolon. */
h1 { color: darkgreen; }
```

### 3. Three Places to Put CSS

| Method | Where it goes | Useful for | Limitation |
| :--- | :--- | :--- | :--- |
| Inline | An element's `style` attribute | Seeing one tiny experiment | Repeats rules across elements |
| Internal | A `style` element inside the HTML `head` | A one-page experiment | Other pages cannot share that block automatically |
| External | A separate `.css` file linked from `head` | A site with several pages | Its relative path must be correct |

**Inline**, inside HTML:

```html
<h1 style="color: darkgreen;">Mama Titi's Kitchen</h1>
```

**Internal**, inside the HTML `head`:

```html
<style>
  h1 { color: darkgreen; }
</style>
```

**External**, also linked from the HTML `head`:

```html
<link rel="stylesheet" href="styles.css">
```

The external file `styles.css` holds CSS alone:

```css
h1 { color: darkgreen; }
```

> [!IMPORTANT]
> Do not put `<style>` tags inside a `.css` file. They belong to HTML.
> For this week's finished work, share one external stylesheet across your pages.

### 4. Follow the Path

For the practice below, keep `menu.html` and `styles.css` beside each other.

```mermaid
flowchart LR
    F["kitchen-css folder"] --> H["menu.html"]
    F --> C["styles.css"]
    H -->|"href = styles.css"| C
```

If you move the stylesheet into a `css` folder, the link from `menu.html` becomes
`href="css/styles.css"`. The path starts from the HTML file's location.
Use the same spelling and capital letters as the real filename.

### 🏋️ Try It Now (Drill 1)

1. In VS Code, create a folder called `kitchen-css` and a file called `menu.html`.
2. Type this small practice page. It is separate from your portfolio.
3. Create `styles.css` in the same folder and add the green `h1` rule above.
4. Save both files. Drag `menu.html` into your browser and refresh after each change.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Menu · Mama Titi's Kitchen</title>
  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <header><h1>Mama Titi's Kitchen</h1></header>
  <main>
    <h2>Lunch menu</h2>
    <article class="dish" id="special">
      <h3>Jollof rice</h3>
      <p class="price">₦1,500</p>
    </article>
    <article class="dish">
      <h3>Beans and plantain</h3>
      <p class="price">₦700</p>
    </article>
    <p>Pick up by the faculty building.</p>
  </main>
  <footer><p>Ask about today's availability.</p></footer>
</body>
</html>
```

**Expected:** the page heading becomes dark green. The words, order and heading levels stay the same.
If it does not change, check the filename, the link's `rel`, and whether both files were saved.
No terminal command or server is needed for this exercise.

---

## Module 2: Select the Right Elements

### 1. Choose by Type, Group or Unique Name

Suppose only the prices should be green. Selecting every `p` would also paint the collection note.
You need a way to choose a named group.

> [!NOTE]
> **The Mental Model:** A selector is an address on an instruction. A type addresses all elements
> of that kind, a class addresses a reusable group, and an ID addresses one uniquely named element.

| Selector | Matches | Example |
| :--- | :--- | :--- |
| `p` | Every paragraph | `p { color: navy; }` |
| `.price` | Every element whose class list includes `price` | `.price { color: darkgreen; }` |
| `#special` | The element with `id="special"` | `#special { border: 2px solid darkgreen; }` |
| `*` | Every element | `* { box-sizing: border-box; }` |

The dot and hash belong in CSS selectors, not in the HTML attribute values.
An HTML element may have several classes separated by spaces, such as `class="dish featured"`.
Reuse a class; keep each ID unique within a page. Existing IDs can still be jump-link targets.

```html
<!-- 🔴 Wrong for a CSS selector written as .price: the dot is in the class name. -->
<p class=".price">₦1,500</p>

<!-- 🟢 Right: the dot is written only in the CSS selector. -->
<p class="price">₦1,500</p>
```

### 2. A Comma and a Space Mean Different Things

```css
/* Both heading types receive the declaration. */
h1, h2 { color: darkgreen; }

/* Only paragraphs inside an article receive it. */
article p { color: navy; }
```

A comma makes a **selector list**: this selector **or** that selector.
A space makes a **descendant selector**: find the second element anywhere inside the first.

```mermaid
flowchart TD
    M["main"] --> A["article.dish"]
    A --> P["p.price: matches article p"]
    M --> N["p: collection note, does not match article p"]
```

### 3. When Two Rules Want the Same Property

The browser resolves competing declarations using the **cascade**, a sequence of decisions.
First check whether a rule matches and its declaration is valid.
For our ordinary, unlayered author rules, compare **specificity**: how precisely a selector targets.

| Among the selectors used here | More specific than |
| :--- | :--- |
| An ID selector, such as `#special` | Class and type selectors |
| A class selector, such as `.price` | Type selectors |
| A type selector, such as `p` | The universal selector `*` |

For equal specificity in these rules, the declaration written later wins.
An ordinary inline declaration beats these ordinary stylesheet declarations for the same property.
Internal and external CSS do **not** have a fixed ranking: specificity and their order matter.

```css
p { color: navy; }
.price { color: darkgreen; }
p { color: maroon; }
```

The price stays dark green. The last paragraph rule does not beat the more specific class rule.
Other paragraphs become maroon because the two `p` rules tie and the later one wins.

> [!IMPORTANT]
> This is the small part of the cascade we need today. It assumes ordinary declarations from your
> own stylesheets, without layers or `!important`. Do not add `!important` to cover up a mistake.
> Find the rule that is winning and explain why.

### 4. Inheritance Is a Different Route

Some values pass from a parent element to its children when the children do not set their own value.
That is **inheritance**. Text colour commonly inherits; margin, padding and borders do not.

```css
body { color: #222222; }
.price { color: darkgreen; }
```

Ordinary text can inherit the body's dark colour. The price has a declaration of its own.
Links can keep their browser-provided colour because a rule on the link beats an inherited value.
A parent's ID does not give inherited colour extra power over a child's own declaration.

### 🏋️ Try It Now (Drill 2)

1. Add the three competing colour rules above to `styles.css`.
2. Predict the two price colours and the collection note's colour before refreshing.
3. Refresh and compare the page with your prediction.
4. Add `.price { color: navy; }` at the end. Predict again.
5. Remove that last experiment after checking it.

**Expected:** initially, both prices are dark green and the collection note is maroon.
With the final class rule added, both prices turn navy: equal specificity, later declaration.
Write one sentence explaining why the last `p` rule did not win over `.price`.

---

## Module 3: Colour and Surfaces

### 1. Text and the Surface Behind It

A price needs to stand out against the card it sits on. Choose the two colours together.
`color` changes foreground text; `background-color` paints behind an element's content and padding.
The normal background painting area also extends beneath its border.

> [!NOTE]
> **The Mental Model:** Paint the ink and the paper as a pair. A useful colour scheme lets people
> read the words and find the important parts without guessing what a colour means.

```css
.dish {
  color: #222222;
  background-color: #fff8e7;
}
```

This sets each dish's text and background. A paragraph with its own colour rule keeps that colour.
A child's transparent background lets the parent's background show through; that is not inheritance.

### 2. Three Ways to Write a Colour

| Form | Example | How to read it |
| :--- | :--- | :--- |
| Named | `darkgreen` | A predefined CSS colour name |
| Hexadecimal | `#006400` | Pairs for red, green and blue in base 16 |
| RGB | `rgb(0, 100, 0)` | Red, green and blue channel values from 0 to 255 |

These three examples describe the same colour.
Hex uses digits `0–9` and letters `a–f`. You do not need to memorise all the combinations.
`#000000` is black; `#ffffff` is white. Letter case does not change a hex colour.
The short form `#fff` expands to `#ffffff`: each character is repeated.

### 3. Borders Need a Style

A **border** draws the edge around the padded content.

```css
.dish {
  border: 2px solid #006400;
}
```

The shorthand above sets border width, style and colour for all four sides.
`solid`, `dashed` and `dotted` are different border styles.
Setting a width alone usually shows no border because its initial style is `none`.

```mermaid
flowchart LR
    B["border: 2px solid #006400"] --> W["2px: thickness"]
    B --> S["solid: line style"]
    B --> C["#006400: line colour"]
```

`border-radius: 8px;` rounds the corners. It does not add space inside the border.
Use `background-color` when you only mean to change the background colour.
The `background` shorthand also resets other background properties, including images.

### 4. Keep the Content Usable

Keep dark text on a light surface for these exercises.
Use visible words such as **Unavailable** as well as any colour change.
Preserve link underlines and the browser's keyboard focus indicator.
Do not hide labels to make a form look tidy.

> [!WARNING]
> Pale text can disappear on a classroom projector even when it looks attractive on your laptop.
> Check the actual words, links and input text. Colour choice alone is not a full accessibility test.

We use solid colours here. If you later try a local background image, remember that its URL is
relative to the **CSS file**, not the HTML page. Meaningful pictures still need HTML images and alt text.

### 🏋️ Try It Now (Drill 3)

1. Add a pale background and a dark solid border to `.dish`.
2. Refresh. Notice that the words still sit close to the border.
3. Temporarily change `solid` to `none`. Predict and then inspect the difference.
4. Restore `solid`. Add `border-radius: 8px;` and inspect the corners.

**Expected:** both dishes receive the background and border; rounding changes the corners only.
If only one changes, inspect both class names. The space problem is the next module's job.

---

## Module 4: The Box Model

### 1. Four Layers (The Takeaway Container Analogy)

Text needs room inside its border, and neighbouring cards need room between them.
Those are two different spaces.

> [!NOTE]
> **The Mental Model:** Content is the food, padding is the spare room inside the container,
> the border is the container wall, and margin is space left outside it on the table.

```mermaid
flowchart TD
    M["Margin: outside space"] --> B["Border: the edge"]
    B --> P["Padding: inside space"]
    P --> C["Content: text or an image"]
```

| Layer | Where | Does the element's background paint it? |
| :--- | :--- | :--- |
| Content | Innermost area | Yes |
| Padding | Between content and border | Yes |
| Border | Around the padding | Background normally paints beneath it; the border can cover it |
| Margin | Outside the border | No |

This set of layers is the **box model**.
For now, measure the ordinary rectangular boxes made by your articles and sections.

### 2. Give the Words Room

```css
.dish {
  padding: 16px;
  margin-bottom: 24px;
}
```

The first rule puts space inside all four sides. The second leaves space below the card.
A `px` is a CSS pixel, a browser measurement unit; it need not equal one physical screen dot.
Zero can be written without a unit: `margin: 0;`.
A non-zero length such as `padding: 16;` is invalid for this property; use `16px`.

> [!TIP]
> Ask which side of the border needs space. Inside means padding; outside means margin.
> Do not add empty paragraphs, repeated spaces or `<br>` tags to push sections apart.

### 3. Read the Shorthand in Order

| CSS | Top | Right | Bottom | Left |
| :--- | :--- | :--- | :--- | :--- |
| `padding: 12px;` | 12 | 12 | 12 | 12 |
| `padding: 12px 24px;` | 12 | 24 | 12 | 24 |
| `padding: 8px 16px 24px;` | 8 | 16 | 24 | 16 |
| `padding: 8px 16px 24px 32px;` | 8 | 16 | 24 | 32 |

Four values travel clockwise: **top, right, bottom, left**.
Two values mean **vertical, horizontal**. Three mean top, horizontal, bottom.
The same order applies to `margin`. Individual sides include `padding-left` and `margin-top`.

```css
/* The later longhand changes only the top. */
.dish {
  padding: 16px;
  padding-top: 24px;
}
```

### 4. Measure Before Guessing

With `box-sizing: content-box`, `width` describes only the content area.
Suppose the content width is 240px, each horizontal padding is 16px and each border is 2px.

```text
Border-to-border width = 240 + 16 + 16 + 2 + 2 = 276px
With 12px left and right margins: 276 + 12 + 12 = 300px
```

Margins sit outside the border width. They are never included by `box-sizing`.
Do not assume every visible gap is the sum of two margins.
Adjacent positive vertical margins between ordinary block elements can **collapse** into one gap,
using the larger margin. Horizontal margins do not collapse in this way.
For a predictable first attempt, use bottom margins for spacing between sibling cards.

### 🏋️ Try It Now (Drill 4)

1. Give `.dish` a `width` of `240px`, `padding` of `16px` and a `2px solid` border.
2. Add `box-sizing: content-box;` so the measurement is explicit.
3. Predict its border-to-border width on paper.
4. Right-click the article in your browser and choose **Inspect**.
5. In Chrome or Edge, select the article in **Elements**; find the box diagram in **Computed**.
6. Read the content, padding and border measurements. Compare them with your sum.

**Expected:** the content is 240px wide; adding the sides gives a 276px border box.
The browser may show fractional numbers elsewhere because of zoom or layout rounding.
Do not include the article's margin in its border-to-border width.

---

## Module 5: Size the Base Layout

### 1. Decide What Width Includes

When you ask for a 240px card, you might mean the whole card, including its padding and border.
`box-sizing` tells the browser which interpretation you want.

> [!NOTE]
> **The Mental Model:** `content-box` measures the food space. `border-box` measures the closed
> container. With the same declared width, adding padding has different consequences.

| Setting | What `width: 240px` measures | With 16px padding and 2px border on each side |
| :--- | :--- | :--- |
| `content-box` | Content only | Border box is 276px |
| `border-box` | Content + padding + border | Border box is 240px; content is 204px |

```mermaid
flowchart LR
    W["Declared width: 240px"] --> C["content-box: add padding and border → 276px"]
    W --> B["border-box: include padding and border → 240px"]
```

These examples assume the declared width is big enough to hold the padding and border.
Some form controls already use `border-box` by default; ordinary articles use `content-box`.
An explicit rule makes your choice consistent:

```css
* { box-sizing: border-box; }
```

This matches all elements. It does not set their width to the same number.

### 2. Let the Page Keep Its Normal Flow

Without a special layout system, block elements such as `header`, `main` and `article`
usually begin on a new line. Their automatic width fills the available horizontal space.
This is part of **normal flow**, the browser's ordinary arrangement of content.

Use it for this week's single-column base layout. Flexbox, Grid and media queries come in Week 9.
A normal inline element such as a text `span` does not take a set width and height like a block does.
Do your sizing experiments on the article, not on a word inside it.

### 3. Width, Maximum Width and Automatic Margins

```css
main {
  width: 90%;
  max-width: 720px;
  margin: 0 auto;
}
```

`90%` uses 90 percent of the containing block's width; here that is the body's content area.
`max-width` is a ceiling. The main region can be narrower, but does not grow beyond 720px.
For a normal block with a constrained width and spare horizontal room, automatic left and right
margins share that room, centring the block. This does not centre its text.

| Unit | Relative to | A useful first use |
| :--- | :--- | :--- |
| `px` | CSS pixels | Border thickness and a measured spacing exercise |
| `%` for width | Containing block width | A content region that fits its parent |
| `rem` | Root element's font size | Spacing that follows the root text size |

If the root font size is 16px, `1rem` is 16px and `2rem` is 32px.
That 16px value is common, not guaranteed. Do not rely on it for every user's browser.

### 4. Let Text Determine Height

Text wraps onto more lines when the window becomes narrower.
`height: 80px` keeps a box at that height even if its content needs more space.
With normal visible overflow, the extra text can paint beyond the box.

```css
/* 🔴 Risky for changing text: the box cannot grow with the paragraph. */
.dish { height: 80px; }

/* 🟢 A minimum allows a taller card when content needs it. */
.dish {
  height: auto;
  min-height: 80px;
}
```

Usually you can omit `height` entirely. The content then determines it.
Do not hide overflowing content to make a screenshot look tidy.
For an existing HTML image, `max-width: 100%; height: auto;` limits it to its container
while preserving its proportions.

### 5. Keep Form Controls Recognisable

Use classes when only some controls should fill the available width.
A blanket `input { width: 100%; }` also targets radio buttons and checkboxes.
Keep their familiar shapes and their labels.

```html
<label for="customer">Name for collection</label>
<input class="text-entry" id="customer" name="customer" type="text">
```

```css
.text-entry {
  box-sizing: border-box;
  width: 100%;
  padding: 8px;
  border: 1px solid #555555;
}
```

Keep the browser's focus indicator. Test with Tab after styling.
Do not change a label's `for`, an input's `id` or `name`, or a button's type just to change its look.
CSS does not make the local demonstration form send a real message.

### 🏋️ Try It Now (Drill 5)

1. In the card experiment, switch `content-box` to `border-box` without changing 240px.
2. Predict the new content width. Inspect the box diagram again.
3. Remove the practice card's fixed width so it can follow its parent.
4. Give `main` the width, maximum width and automatic margins above.
5. Add a longer collection note. Narrow the browser and inspect the page again.

**Expected:** the measured card first becomes 240px border to border, with 204px of content.
After removing its fixed width, it fits inside the main region. The main region stops growing at
720px. Text can wrap and make the cards taller.

---

## Module 6: Rookie Traps & Debugging Guide

### 1. Follow the Evidence

> [!NOTE]
> **The Mental Model:** Debugging is tracing an instruction from its file to its target.
> Check that the browser received it, that it matches, and that it wins before changing the design.

```mermaid
flowchart TD
    A["Saved both files and refreshed?"] --> B["Correct stylesheet path and rel?"]
    B --> C["Valid property and value?"]
    C --> D["Selector matches this element?"]
    D --> E["Another declaration wins?"]
    E --> F["Measure content, padding and border"]
```

### 2. What the Browser Shows

| What you see | What happened | How to fix it |
| :--- | :--- | :--- |
| All your CSS is absent | The file is missing, unsaved or linked incorrectly | Check `rel="stylesheet"`, the path, filename and save state |
| `net::ERR_FILE_NOT_FOUND` for the CSS in Chrome on a local file | The browser could not find that file | Open the actual folder and correct the `href`; servers may report 404 instead |
| One declaration is ignored | A property or value is invalid, such as `padding: 16` | Check spelling, colon, semicolon and units |
| A rule exists but changes nothing | Its selector does not match | Compare `.price` with the actual HTML class |
| A declaration is crossed out in the Styles pane | Another declaration can be winning | Inspect specificity and order; invalid declarations may also show warnings |
| The border is missing | Border style is `none` | Set a style such as `solid` along with width and colour |
| Space inside the card never increases | You changed its margin | Increase padding for inside space |
| A 100%-wide box spills out | Padding and borders were added to a content-box width | Use border-box and inspect margins as well |
| Text runs past a card's background | A fixed height is smaller than the text needs | Remove the fixed height or use a minimum height |
| A DevTools change disappears after reload | It was only a browser experiment | Repeat the chosen edit in `styles.css`, save and refresh |

### 🏋️ Try It Now (Drill 6)

1. Change one `.dish` declaration to `padding: 16;` in the practice stylesheet.
2. Save and refresh. Inspect the article and find the invalid declaration.
3. Restore its unit. Then add a second `.dish` padding rule later in the file.
4. Inspect which declaration wins, and remove the duplicate after checking.

**Expected:** an invalid declaration is ignored, while other valid declarations still apply.
The later equal-specificity rule wins when both are valid.
Fix one cause at a time; a page need not show a large error message when CSS is wrong.

---

## 🎯 Week 08 Hands-on Classroom Exercises

### Level 1 — Connect and Target · 15 minutes

Use the `kitchen-css` practice folder. Work through Drills 1 and 2.

1. Link the external stylesheet and prove the `h1` rule works.
2. Use one class rule to change both prices without changing the collection note.
3. Predict and check an equal-specificity conflict.
4. Explain what the dot in `.price` does to your partner.

**Checkpoint:** show the HTML class, the CSS selector and its visible effect.
Take turns at the keyboard. Save before swapping.

### Level 2 — Paint, Space and Measure · 20 minutes

Continue on the kitchen page with Drills 3–6.

1. Give both cards readable text, a background and a visible border.
2. Give the words inside space and the cards outside space.
3. Measure the 240px experiment under both box-sizing settings.
4. Remove the fixed card width and use a limited-width main region.
5. Make and repair one invalid declaration. Explain the evidence you used.

**Checkpoint:** show the two width calculations and identify which measurement includes the border.
If you finish early, replace a spacing value with `1rem` and explain what it depends on.

### Level 3 — Start Your Portfolio's Base Layout · 30 minutes

Open your own Week 7 portfolio. This starts the graded deliverable that Assignment 05 finishes.

1. Make a backup copy before changing it.
2. Add one external stylesheet and link it from `index.html`, `contact.html` and `thanks.html`.
3. Choose readable text/background colours and a consistent section treatment.
4. Use normal flow, a sensible content-width limit, padding and margins.
5. Check your contact form and navigation with the keyboard after styling.
6. Save all pages and the stylesheet. Reopen the saved files from your folder.

**Checkpoint:** changing one shared rule visibly affects all three pages.
Keep the existing content, semantic landmarks, labels and validation working.
Assignment 05 contains the precise submission and marking requirements; this is not a worked solution.

### Shared Device or No Laptop?

On a shared laptop, keep separate portfolio folders and swap the keyboard halfway through each level.
Each learner types and explains their own changes.
Without a laptop, draw a labelled box, write the two width calculations, mark selector matches on
paper and sketch your portfolio spacing. Keep that work and arrange a device turn with the tutor.
Paper planning is useful preparation; it is not evidence that the website was built or tested.

### Show & Tell, Then Ship

During the 10-minute show & tell, demonstrate one margin/padding choice and explain one winning rule.
During the final 10 minutes, save, reopen the pages and read Assignment 05.
Keep your portfolio locally; Git and GitHub publishing arrive in Week 11.

---

<!-- pagebreak -->

## 📚 Curated Deep-Dive References

* [MDN: Getting started with CSS](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics/Getting_started) — Connecting a stylesheet and reading a rule; skip state selectors for now.
* [MDN: Basic CSS selectors](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics/Basic_selectors) — Type, class, ID and universal selectors.
* [MDN: Handling conflicts](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics/Handling_conflicts) — Revisit inheritance, specificity and source order; advanced cascade topics can wait.
* [MDN: Backgrounds and borders](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics/Backgrounds_and_borders) — Read the background-colour and border examples; image effects are optional.
* [MDN: The box model](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics/Box_model) — Compare the standard and alternative sizing models.
* [MDN: Sizing items in CSS](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics/Sizing) — Understand percentage widths, limits and natural sizes.
* [MDN: CSS values and units](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics/Values_and_units) — Look up colour notation and length units as needed.

### Sources

- Programme curriculum §4, Week 08, CSS I — Fundamentals: inline/internal/external CSS, selectors,
  colour, backgrounds, borders, the box model, box-sizing, width/height and margin/padding.
- Curriculum deliverable: “Style the portfolio's base layout”. The private curriculum is not included.
- Technical explanations checked against the MDN references above; exercises and examples are original.
- Session duration follows the programme's confirmed 120-minute format.
- Links checked 25 November 2026.
