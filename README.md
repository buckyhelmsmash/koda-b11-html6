# Clove Hair Salon landing page

A static landing page for Clove, an Aveda concept salon in the East Village, built with plain HTML and CSS. I made it to practice page layout with flexbox. One media query at `768px` switches the page from the desktop layout to a single-column mobile layout.

## Preview

### Desktop (above 768px)

![Desktop layout](snapshot/desktop.png)

### Mobile (768px and below)

![Mobile layout](snapshot/mobile.png)

## Page sections

| Section | Class          | Content                                                     |
| ------- | -------------- | ----------------------------------------------------------- |
| Header  | `.site-header` | Logo, navigation links, and a Book button                   |
| Hero    | `.hero`        | Headline, intro text, two call-to-action buttons, plant art |
| Marquee | `.marquee`     | A yellow band with current promotions                       |
| Ritual  | `.ritual`      | Four numbered cards for the steps of a salon visit          |
| Team    | `.team`        | Five stylist cards with role, bio, and prices               |
| Visit   | `.visit`       | Address, opening hours, and booking links                   |
| Footer  | `.site-footer` | Logo, address, and copyright                                |

## How the layout works

### Desktop

Flexbox handles the layout of every section except the marquee, which is a single line of text. The main rules:

- `.site-header` uses `justify-content: space-between`. The logo goes to the left edge, the Book button goes to the right edge, and the nav sits between them.
- `.hero__content` is a flex column. `.hero__actions` puts the two buttons side by side in a row.
- `.ritual__cards` uses `flex-wrap: wrap`, and each card has `flex: 1 1 22rem`. All four cards fit in one row on a wide screen.
- `.team__grid` builds two rows with flexbox. Row 1 holds the wide card for Giovanna and one normal card. Row 2 holds three normal cards.
- `.visit` puts the address, hours, and booking columns side by side with `justify-content: space-around`.
- `.site-footer` is a flex column with `align-items: center`.

The plant images in the hero are the only elements that use `position: absolute`. They are decoration and sit behind the text with a negative `z-index`.

### The team grid

The team cards use a 3-column width that I calculate with `calc()`. Every row has `1rem` gaps.

```css
.team-card {
  flex: 1 1 calc((100% - 2rem) / 3);
}
.team-card--wide {
  flex: 2 1 calc((200% - 1rem) / 3);
}
```

A normal card is one column wide, so three cards and two gaps fill a row. The wide card is two columns plus one gap wide. With one normal card next to it, the row is full, so the next card wraps to row 2. The edges of both rows line up.

> [!NOTE]
> The `/ 3` has to be inside `calc()`. When I wrote `calc(100% - 2rem) / 3`, the browser treated the whole `flex` rule as invalid and dropped it. Every card then fell back to `flex: 0 1 auto` and became as wide as its text.

### Mobile (`max-width: 768px`)

The project allows only one breakpoint, so all mobile changes are in a single media query:

- The header becomes a column. The Book button gets `align-self: stretch` and fills the width.
- The hero text is centered, and the two buttons stack and fill the width.
- Each ritual card gets `flex: 1 1 calc(50% - 1rem)` with `min-width: 22rem`. The cards form a 2x2 grid. When two cards no longer fit side by side, they drop to one column.
- `.team__grid` and `.team-card__chips` switch to `flex-direction: column`, so every stylist card takes the full width.
- `.visit` becomes a column, and the section padding shrinks from `8rem 14.4rem` to `4rem 2.4rem`.

## Flex shorthand

I use `flex: <grow> <shrink> <basis>` in many places. Here is what each value does:

| Property      | Meaning                                                               |
| ------------- | --------------------------------------------------------------------- |
| `flex-basis`  | Starting width of the item before free space is shared                |
| `flex-grow`   | How much leftover space in the row the item takes, relative to others |
| `flex-shrink` | How much the item shrinks when the row is too narrow                  |

## Project structure

```
.
├── index.html     # page markup
├── style.css      # base styles, desktop layout, and the 768px media query
├── assets/        # plant illustrations, stylist icons, footer logo
└── snapshot/      # screenshots for each breakpoint
```

## Tech

- HTML5
- CSS3: flexbox, custom properties, `calc()`, `clamp()`, media queries
- Google Fonts: [Quicksand](https://fonts.google.com/specimen/Quicksand) and [DM Sans](https://fonts.google.com/specimen/DM+Sans)

## Reference design

[Clove Beauty & Hair Salon Figma template](https://figmatemplify.net/component/clove-beauty-hair-salon-figma-landing-page-free-template)
