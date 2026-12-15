# CSS Architecture: How to Organise Styles in a Project 🏗️

![CSS Architecture: How to Organise Styles in a Project](cover.png)

> File structure, OOCSS, SMACSS, Atomic CSS and BEM compared, and a simple layered setup that keeps styles under control.

📖 Read on the blog: [blog.zimin.dev/css-architecture-how-to-organise-styles](https://blog.zimin.dev/css-architecture-how-to-organise-styles/)

▶️ Live demo: [zimindev.github.io/blog-css-architecture](https://zimindev.github.io/blog-css-architecture/)

Hi, friends! In the first week any CSS looks tidy. Half a year later there are 4,000 lines, and everyone is afraid to delete anything. Architecture is simply a set of agreements that prevents this.

## Four well-known approaches

**OOCSS**: separate the structure from the look, so the parts can be combined.

```css
.btn         { padding: 12px 24px; border: 0; }  /* structure */
.btn-primary { background: #1f6feb; color: #fff; } /* look */
```

**SMACSS**: divide the styles into five groups: base, layout, module, state and theme.

```css
.l-sidebar { width: 300px; }    /* layout */
.menu { }                       /* module */
.is-open { display: block; }    /* state */
```

**Atomic CSS**: one class, one property. Tailwind CSS works on this idea.

```css
.p-4  { padding: 1rem; }
.flex { display: flex; }
```

**BEM**: names that show the relationship: block, element, modifier.

```css
.card { }
.card__title { }
.card--featured { }
```

## A simple file structure

```text
css/
├── style.css          entry point
├── base/
│   ├── reset.css
│   ├── variables.css
│   └── typography.css
├── layout/
│   ├── header.css
│   └── footer.css
├── components/
│   ├── button.css
│   └── card.css
└── utilities.css
```

One component, one file. If you delete a component, you delete its file and nothing is left behind.

## Fix the order with layers

`style.css`:

```css
@layer base, layout, components, utilities;

@import url("base/reset.css") layer(base);
@import url("layout/header.css") layer(layout);
@import url("components/button.css") layer(components);
@import url("utilities.css") layer(utilities);
```

For a live site, combine these files into one during the build, because every `@import` is an extra request. Vite and PostCSS can do it.

## An example: BEM, variables and one utility

```html
<div class="cards">
  <article class="card">
    <h3 class="card__title">Normal</h3>
    <p class="card__text">The base block.</p>
  </article>
  <article class="card card--featured">
    <h3 class="card__title">Featured</h3>
    <p class="card__text">The modifier changes one variable.</p>
  </article>
  <article class="card u-center">
    <h3 class="card__title">Centred</h3>
    <p class="card__text">One utility class.</p>
  </article>
</div>
```

```css
@layer layout, components, utilities;

@layer layout {
  .cards {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
    gap: 20px;
  }
}

@layer components {
  .card {
    --card-accent: #8b949e;
    padding: 20px;
    border: 2px solid var(--card-accent);
    border-radius: 14px;
  }

  .card__title { margin: 0 0 8px; color: var(--card-accent); }
  .card__text  { margin: 0; }

  .card--featured { --card-accent: #ffa657; }
}

@layer utilities {
  .u-center { text-align: center; }
}
```

## Rules that really help

- Choose one approach and write it down in the README.
- Style with classes, do not go deeper than two levels.
- Keep colours, spacing and radii in variables.
- Do not use `!important` to win an argument with your own code.

Details about BEM are in [a separate post](https://blog.zimin.dev/introduction-to-bem/).

## Code examples

The demo is in `index.html` and `style.css`. All snippets from the article as separate files:

- [01-four-well-known-approaches.css](examples/01-four-well-known-approaches.css)
- [02-four-well-known-approaches.css](examples/02-four-well-known-approaches.css)
- [03-four-well-known-approaches.css](examples/03-four-well-known-approaches.css)
- [04-four-well-known-approaches.css](examples/04-four-well-known-approaches.css)
- [05-a-simple-file-structure.txt](examples/05-a-simple-file-structure.txt)
- [06-fix-the-order-with-layers.css](examples/06-fix-the-order-with-layers.css)
- [07-an-example-bem-variables-and-one-utility.html](examples/07-an-example-bem-variables-and-one-utility.html)
- [08-an-example-bem-variables-and-one-utility.css](examples/08-an-example-bem-variables-and-one-utility.css)

---

Author: [Sasha Zimin](https://zimin.dev) · Blog: [blog.zimin.dev](https://blog.zimin.dev)
