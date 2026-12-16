# Responsive Navbar with CSS Breakpoints

A small practice project for building a responsive site header with plain HTML and CSS. The navbar uses absolute positioning on desktop. Below `768px`, a single media query turns it into a stacked, centered mobile layout.

## Preview

### Desktop (above 768px)

The logo sits on the left, the nav links are centered, and the **Book** button is on the right.

![Desktop layout](snapshot/%3Emedium.png)

### Mobile (768px and below)

All items stack vertically and are centered. The **Book** button stretches across the full width.

![Mobile layout](snapshot/%3Cmedium.png)

To see the breakpoint in action, open DevTools, turn on the device toolbar (`Ctrl+Shift+M`), and resize past `768px`.

## How it works

### Desktop layout

`.site-header` is `position: relative`. That makes it the anchor for its absolutely positioned children:

| Element     | Technique                                                                                             |
| ----------- | ----------------------------------------------------------------------------------------------------- |
| `.logo`     | Stays in normal flow, so it sets the header height                                                    |
| `.site-nav` | `position: absolute` with `inset: 0` and `margin: auto` to center it both ways                        |
| `.btn`      | `position: absolute`, `right: 4rem`, `top/bottom: 0` and `margin-block: auto` to center it vertically |

### Mobile layout (`max-width: 768px`)

The media query puts every element back into normal flow:

- `position: static` on the header, its direct children (`.site-header > *`), and the nav links
- `display: block` so each item takes its own row
- `text-align: center` to center the content
- The width and height set on `.site-nav` are cleared with `unset`

> [!NOTE]
> A media query adds **no specificity**. The desktop rule `.site-header .btn` has two classes, so it beats a generic `.site-header *` reset. To override it, the mobile query repeats the same `.site-header .btn` selector. Because it has equal specificity and comes later in the file, it wins.

## Project structure

```
.
├── index.html      # Header markup: logo, nav, CTA button
├── style.css       # Base styles, desktop layout, and the 768px breakpoint
└── snapshot/       # Screenshots for each breakpoint
```

## Tech

- HTML5
- CSS3 (custom properties, media queries)
- Google Fonts: [Quicksand](https://fonts.google.com/specimen/Quicksand) and [DM Sans](https://fonts.google.com/specimen/DM+Sans)

## Reference Design

[Clove Beauty & Hair Salon Figma template](https://figmatemplify.net/component/clove-beauty-hair-salon-figma-landing-page-free-template).
