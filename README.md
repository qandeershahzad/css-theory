# CSS Theory Assignment
**Name:** Qandeer Shahzad
**Bootcamp:** MERN Stack + AI Engineering Bootcamp
**Week:** 2

---

## Q1 – What is CSS and how do you add it to an HTML page?

CSS stands for **Cascading Style Sheets**. It is a language used to style HTML pages — basically it controls how your webpage looks. Without CSS, every webpage would just be plain black text on a white background with no colors, fonts, layouts, or anything.

The problem CSS solves is simple: HTML gives you the structure (headings, paragraphs, buttons), but it has nothing to do with design. CSS is what makes a page actually look good.

There are **three ways** to add CSS to an HTML page:

**1. External CSS** — a separate `.css` file linked in the HTML. This is the recommended method because you can reuse one CSS file across many pages, your code stays organized, and it loads faster due to browser caching.

**2. Internal CSS** — written inside a `<style>` tag in the `<head>` of your HTML. Okay for small single-page projects.

**3. Inline CSS** — written directly inside an HTML tag using the `style=""` attribute. This is the least preferred method because it mixes design with structure and becomes very hard to maintain.

### Code Examples:

**External CSS (recommended):**
```html
<!-- index.html -->
<head>
  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <h1>Hello World</h1>
</body>
```
```css
/* styles.css */
h1 {
  color: blue;
  font-size: 32px;
}
```

**Internal CSS:**
```html
<head>
  <style>
    h1 {
      color: green;
    }
  </style>
</head>
<body>
  <h1>Hello World</h1>
</body>
```

**Inline CSS:**
```html
<h1 style="color: red; font-size: 24px;">Hello World</h1>
```

External CSS is preferred in real projects because it keeps your HTML clean, it's easier to maintain, and one file can style the entire website.

---

## Q2 – Explain CSS Selectors with examples.

CSS selectors are how we tell the browser which HTML element we want to style. Think of them like a way of pointing at specific elements.

**Element Selector** — targets all elements of that type.
```css
p {
  color: gray;
}
```

**Class Selector** — targets elements with a specific class. A class can be used on multiple elements. Uses a dot `.`
```css
.card {
  background-color: white;
  border-radius: 8px;
}
```

**ID Selector** — targets one specific element. IDs must be unique — you cannot use the same ID on multiple elements. Uses a hash `#`
```css
#header {
  background-color: navy;
}
```

**Group Selector** — targets multiple selectors at once, separated by commas.
```css
h1, h2, h3 {
  font-family: Arial, sans-serif;
}
```

**Descendant Selector** — targets any element inside another, no matter how deep.
```css
div p {
  color: darkblue;
}
```

**Child Selector** — targets only direct children using `>`
```css
ul > li {
  list-style: square;
}
```

**Universal Selector** — targets every single element on the page.
```css
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}
```

**Class vs ID:**
- ID has higher specificity than a class. So if both target the same element, the ID style wins.
- You **can** use the same class on multiple elements — that is the whole point of classes.
- You **cannot** use the same ID on multiple elements — IDs must be unique in a page.
- Child selector `>` targets only direct children. Descendant selector (space) targets any nested element no matter how deep.

---

## Q3 – What is the CSS Box Model? Explain each layer.

Every HTML element on a webpage is basically a rectangular box. The CSS Box Model describes the four layers that make up that box from inside to outside:

**1. Content** — the innermost layer. This is where your actual text or image lives. You control its size with `width` and `height`.

**2. Padding** — the space between the content and the border. Padding is inside the border, so it has the same background color as the element.

**3. Border** — a line that goes around the padding and content. You can style it with thickness, color, and style (solid, dashed, etc.)

**4. Margin** — the outermost layer. It is the space between this element and other elements around it. Margin is transparent — it has no background color.

**`box-sizing: content-box` vs `box-sizing: border-box`:**

With `content-box` (the default), when you set `width: 300px`, that is only the content area. Padding and border get added on top of that, so the actual visible box ends up larger than 300px.

With `border-box`, the `width` includes padding and border together. So if you say `width: 300px` with `border-box`, the total visible box is exactly 300px. This is what professional projects use because it is much easier to control layouts.

`margin: 0 auto` centers a block-level element horizontally on the page — 0 top/bottom margin, and equal automatic margin on left and right.

### Code Example:

```css
.box {
  width: 300px;
  padding: 20px;
  border: 2px solid black;
  margin: 16px;
  box-sizing: border-box;
}
```

With `border-box`, this element will be exactly 300px wide including the padding and border. Very clean and predictable.

---

## Q4 – Explain CSS Colors. What are the different ways to define a color?

CSS gives us five main ways to write colors:

**1. Named Colors** — simple English words for common colors.
```css
color: orange;
```

**2. HEX** — a 6-digit code starting with `#`. Most commonly used by developers because design tools like Figma give HEX values directly.
```css
color: #F97316;
```

**3. RGB** — defines color using Red, Green, Blue values from 0 to 255.
```css
color: rgb(249, 115, 22);
```

**4. RGBA** — same as RGB but with an Alpha channel (the 'A') that controls transparency. 0 is fully transparent, 1 is fully visible.
```css
color: rgba(249, 115, 22, 1);
```

**5. HSL** — Hue, Saturation, Lightness. More intuitive when you want to adjust shades.
```css
color: hsl(24, 94%, 53%);
```

**`opacity: 0.5` vs `rgba(0,0,0,0.5)`:**

`opacity: 0.5` makes the entire element transparent — the element itself AND all its child elements become semi-transparent. You cannot make just the background transparent this way.

`rgba()` only affects the specific color property you apply it to (like background-color). Child elements are not affected at all. This is why developers prefer `rgba()` for transparent backgrounds.

### All five formats for #F97316 (orange):

```css
.example {
  /* Named */
  color: orange;

  /* HEX */
  color: #F97316;

  /* RGB */
  color: rgb(249, 115, 22);

  /* RGBA */
  color: rgba(249, 115, 22, 1);

  /* HSL */
  color: hsl(24, 94%, 53%);
}
```

---

## Q5 – What are CSS Units? Explain px, %, rem, em, vh, and vw.

CSS units tell the browser how big something should be. Each unit is relative to something different.

**px (pixels)** — a fixed unit. 1px = 1 pixel on screen. Not affected by anything. Good for borders, box shadows, things that should not scale.
```css
border: 2px solid black;
```

**% (Percentage)** — relative to the parent element's size. If parent is 500px wide and child is `width: 50%`, the child is 250px.
```css
.child {
  width: 50%;
}
```

**rem (Root em)** — relative to the root element's font-size (which is `html { font-size: 16px }` by default). So `1rem = 16px`. This is the preferred unit for font sizes because if a user increases their browser font size for accessibility, `rem` values scale with it but `px` values do not.
```css
font-size: 1.5rem; /* 24px */
```

**em** — relative to the font-size of the current element's parent. Can get confusing when nested.
```css
.card p {
  font-size: 1.2em; /* 1.2x the parent's font-size */
}
```

**vh (Viewport Height)** — 1vh = 1% of the browser window height. `100vh` means full screen height. Great for hero sections.
```css
.hero {
  height: 100vh;
}
```

**vw (Viewport Width)** — 1vw = 1% of the browser window width. Good for fluid typography.
```css
font-size: 5vw;
```

**Golden Rule:**
- Font sizes → use `rem` (accessibility-friendly)
- Widths → use `%` or `rem` for max-width
- Full-screen sections → use `vh`

### Code Example – Hero Section:

```css
.hero {
  height: 100vh;
  font-size: clamp(1rem, 5vw, 3rem); /* scales with viewport */
  max-width: 75rem; /* 1200px equivalent */
  margin: 0 auto;
  display: flex;
  align-items: center;
  justify-content: center;
}
```

---

## Q6 – What is CSS Specificity and how does the Cascade work?

When multiple CSS rules target the same element, the browser uses **specificity** to decide which rule wins.

Specificity is calculated as a score with four parts: `inline, ID, class, element`

| Selector | Specificity Score |
|---|---|
| Element (`p`, `h1`) | 0-0-0-1 |
| Class (`.box`), attribute, pseudo-class | 0-0-1-0 |
| ID (`#header`) | 0-1-0-0 |
| Inline style | 1-0-0-0 |

Class has higher specificity than element. ID has higher specificity than class. Inline styles beat everything.

**The Cascade** means three things work together:
1. **Specificity** — higher specificity wins
2. **Source Order** — if two rules have equal specificity, the one that appears last in the CSS wins
3. **Inheritance** — some properties (like `color`, `font-size`) are inherited from parent to child automatically

**`!important`** — overrides everything, even inline styles. It should be avoided because it breaks the natural cascade, makes debugging very hard, and is a sign that your CSS is not well organized. The only acceptable use is in utility classes or to override third-party library styles you cannot change.

### Code Example:

```html
<p id="intro" class="text">Hello</p>
```

```css
/* Specificity: 0-0-0-1 — element selector */
p {
  color: green;
}

/* Specificity: 0-0-1-0 — class selector */
.text {
  color: blue;
}

/* Specificity: 0-1-0-0 — ID selector — THIS WINS */
#intro {
  color: red;
}
```

The paragraph will be **red** because the ID selector has the highest specificity.

---

## Q7 – Explain CSS Flexbox. How does it differ from block layout?

In normal **block layout**, elements stack on top of each other vertically. You have very little control over how they sit next to each other or how they align.

**Flexbox** (Flexible Box Layout) is a one-dimensional layout system. When you write `display: flex` on a container, all its direct children (flex items) automatically line up in a row and you get powerful control over how they are positioned.

**Key Flexbox Properties:**

**`flex-direction`** — controls the direction items flow. Default is `row` (horizontal). Can be `column` for vertical.
```css
flex-direction: row | column | row-reverse | column-reverse;
```

**`justify-content`** — aligns items along the **main axis** (horizontal by default). Controls spacing between items.
```css
justify-content: flex-start | center | flex-end | space-between | space-around;
```

**`align-items`** — aligns items along the **cross axis** (vertical by default).
```css
align-items: stretch | center | flex-start | flex-end;
```

**`flex-wrap`** — by default, flex items try to fit in one line. `flex-wrap: wrap` lets them wrap to the next line when there is not enough space.

**`gap`** — adds space between flex items.
```css
gap: 16px;
```

**`flex: 1`** — tells a flex item to grow and fill all available space. If two items both have `flex: 1`, they share space equally.

**Centering both horizontally and vertically with Flexbox:**
```css
.container {
  display: flex;
  justify-content: center;
  align-items: center;
}
```

**Real-world use cases:**
1. Navigation bar — logo on left, links on right
2. Card grid — equal-height cards side by side

### Code Example – Flexbox Navbar:

```html
<nav class="navbar">
  <div class="logo">MyBrand</div>
  <ul class="nav-links">
    <li><a href="#">Home</a></li>
    <li><a href="#">About</a></li>
    <li><a href="#">Contact</a></li>
  </ul>
</nav>
```

```css
.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 16px 32px;
  background-color: #1e293b;
}

.logo {
  color: white;
  font-size: 1.5rem;
  font-weight: bold;
}

.nav-links {
  display: flex;
  list-style: none;
  gap: 24px;
  margin: 0;
  padding: 0;
}

.nav-links a {
  color: white;
  text-decoration: none;
  font-size: 1rem;
}
```

---

## Q8 – What are CSS Pseudo-classes and Pseudo-elements?

**Pseudo-classes** use a single colon `:` and target an element based on its **state or position**. They do not add any HTML element.

**Pseudo-elements** use double colon `::` and create **virtual content** that does not exist in the HTML. `::before` and `::after` require the `content` property to actually appear — without `content: ""`, they are invisible.

**Common Pseudo-classes:**

`:hover` — triggers when user hovers over an element.

`:focus` — triggers when an input is selected/clicked.

`:nth-child()` — targets elements by position. `:nth-child(2n)` selects every even element. `:nth-child(3n)` selects every 3rd element.

`:not()` — targets elements that do NOT match the selector inside.

**Common Pseudo-elements:**

`::before` — inserts virtual content before an element's content.

`::after` — inserts virtual content after an element's content.

`::placeholder` — styles the placeholder text inside an input.

`::before` and `::after` do NOT add real HTML elements. They exist only in CSS and are not part of the DOM. The `content` property is required for them to appear.

### Code Example:

```css
/* Button turns orange on hover */
button:hover {
  background-color: #F97316;
  color: white;
  cursor: pointer;
}

/* Focus state for accessibility */
button:focus {
  outline: 3px solid #F97316;
}

/* Star before every .featured list item */
.featured::before {
  content: "★ ";
  color: gold;
}

/* Style every 3rd list item */
li:nth-child(3n) {
  background-color: #f0f0f0;
}

/* Style placeholder text grey */
input::placeholder {
  color: #9ca3af;
  font-style: italic;
}
```

---

## Q9 – Explain CSS Transitions and Animations.

Both transitions and animations let you add motion to elements without JavaScript, but they work differently.

**Transitions** — happen between two states. They need a trigger (like `:hover`, `:focus`, a class being added by JavaScript). You define what property changes, how long it takes, and how it eases.

```css
transition: property duration timing-function delay;
```

**Timing functions:**
- `ease` — starts slow, speeds up, ends slow (default, feels natural)
- `ease-in` — starts slow, ends fast
- `ease-out` — starts fast, ends slow (great for things coming to rest)
- `linear` — constant speed throughout

You can have multiple transitions on one element:
```css
transition: transform 0.3s ease, box-shadow 0.3s ease;
```

**Animations** — do not need a trigger. They play automatically and can loop. You define keyframes using `@keyframes` and then apply them with the `animation` shorthand.

`animation-iteration-count: infinite` makes the animation loop forever.

`animation-fill-mode: forwards` means the element stays at the final keyframe state after the animation ends instead of snapping back to the original.

**Why use `transform` and `opacity` for animations instead of `width` or `margin`?**
Because `transform` and `opacity` are animated on the GPU — the browser does not need to recalculate the entire page layout. Animating `width` or `margin` triggers layout recalculation (reflow) which is expensive and causes janky animations.

### Code Example – Card with hover transition + fade-in animation:

```html
<div class="card">
  <h2>Hello</h2>
  <p>This card fades in and lifts on hover.</p>
</div>
```

```css
/* Fade-in animation on page load */
@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.card {
  background-color: white;
  padding: 24px;
  border-radius: 12px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);

  /* Hover transition */
  transition: transform 0.3s ease, box-shadow 0.3s ease;

  /* Fade-in animation on load */
  animation: fadeInUp 0.6s ease forwards;
}

.card:hover {
  transform: translateY(-8px);
  box-shadow: 0 12px 24px rgba(0, 0, 0, 0.2);
}
```

---

## Q10 – What is Responsive Web Design? Explain Media Queries, CSS Variables, and Mobile-First approach.

**Responsive Web Design** means building websites that look good on all screen sizes — phones, tablets, laptops, and desktops. Instead of building separate sites, one codebase adapts to every screen.

---

### Part A – Media Queries

A media query lets you apply CSS only when certain conditions are true, like the screen being wider than a certain size.

```css
@media (min-width: 768px) {
  /* This CSS only runs on screens 768px or wider */
}
```

**Standard industry breakpoints:**
- Mobile: default (no media query)
- Tablet: `768px`
- Laptop: `1024px`
- Desktop: `1280px+`

---

### Part B – Mobile-First

Mobile-First means you write your base CSS for mobile screens first, then use `min-width` media queries to add styles as the screen gets larger.

This is the industry standard because most web traffic comes from mobile, mobile CSS is simpler (one column, stacked), and it forces you to prioritize the most important content.

Desktop-First is the opposite — you start with a wide layout and use `max-width` to shrink things for mobile. This approach often results in messy overrides.

In mobile-first, you use `min-width` in media queries.

---

### Part C – CSS Variables (Custom Properties)

CSS variables are defined with `--` and used with `var()`. They are defined in `:root` so they are accessible everywhere.

```css
:root {
  --primary-color: #F97316;
}

button {
  background-color: var(--primary-color);
}
```

`var(--color, fallback)` — if `--color` is not defined, it uses the fallback value.

CSS variables make dark mode easy because you just redefine the variables — all elements using those variables update automatically.

`@media (prefers-color-scheme: dark)` — automatically detects if the user's OS is in dark mode.

Yes, JavaScript can read and change CSS variables using `getComputedStyle()` and `setProperty()`.

---

### Full Code Example:

```css
/* ===================== */
/* Design System in :root */
/* ===================== */
:root {
  --color-bg: #ffffff;
  --color-text: #1e293b;
  --color-primary: #F97316;
  --color-card: #f8fafc;
  --font-size-base: 1rem;
  --spacing-sm: 8px;
  --spacing-md: 16px;
  --spacing-lg: 32px;
}

/* ===================== */
/* Dark Mode Theme       */
/* ===================== */
[data-theme='dark'] {
  --color-bg: #0f172a;
  --color-text: #f1f5f9;
  --color-card: #1e293b;
}

/* Also support OS-level dark mode */
@media (prefers-color-scheme: dark) {
  :root {
    --color-bg: #0f172a;
    --color-text: #f1f5f9;
    --color-card: #1e293b;
  }
}

/* ===================== */
/* Base Styles (Mobile)  */
/* ===================== */
body {
  background-color: var(--color-bg);
  color: var(--color-text);
  font-size: var(--font-size-base);
  padding: var(--spacing-md);
  margin: 0;
}

.container {
  width: 100%;
  padding: var(--spacing-md);
}

.card {
  background-color: var(--color-card);
  padding: var(--spacing-md);
  border-radius: 8px;
  margin-bottom: var(--spacing-md);
}

/* ===================== */
/* Tablet (768px+)       */
/* ===================== */
@media (min-width: 768px) {
  .container {
    max-width: 48rem;
    margin: 0 auto;
  }

  .card-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: var(--spacing-md);
  }
}

/* ===================== */
/* Desktop (1024px+)     */
/* ===================== */
@media (min-width: 1024px) {
  .container {
    max-width: 64rem;
  }

  .card-grid {
    grid-template-columns: repeat(3, 1fr);
  }
}
```
