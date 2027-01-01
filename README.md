# Myntra Clone (HTML & CSS)

A clone of the Myntra home page that I built with plain HTML and CSS, as practice for interviews and to strengthen my front-end fundamentals. It uses no frameworks and no JavaScript, so every layout decision is visible in two small files.

## Why I built this

I wanted to practise turning a real, familiar website into code: splitting a page into sections, picking the right HTML elements and lining everything up with CSS. Recreating an existing layout gives a clear target, which makes mistakes easy to spot and useful to learn from. It also gives me a concrete project to walk through in an interview.

## What is on the page

- **Header** with the logo, category navigation (Men, Women, Kids, Home & Living, Beauty, Studio), a search bar, and Profile, Wishlist and Bag actions
- **Hover effect** that draws a pink underline under navigation links
- **Main banner** across the full width of the page
- **Medal Worthy Brands to Bag**, a grid of offer cards
- **Shop by Category**, a grid of category cards
- **Footer** with shopping links and a copyright line

## Concepts I practised

| Topic | What I used |
| --- | --- |
| Page structure | `header`, `nav`, `main`, `footer` |
| Flexbox | `justify-content`, `align-items`, `flex-direction`, `flex-wrap`, `flex-grow` |
| Box model | `margin`, `padding`, `border`, `box-sizing` |
| Selectors | universal, class, descendant and `:hover` |
| Icons | Google Material Symbols, loading only the icons the page needs |

## Project structure

```
Myntra-Clone/
├── index.html        # page markup
├── index.css         # all styles
├── LICENSE           # MIT license
└── images/
    ├── myntra_logo.webp
    ├── banner.jpg
    ├── offers/       # offer cards
    └── categories/   # category cards
```

## How to run it

1. Clone the repository:
   ```bash
   git clone https://github.com/chowhanm25/Myntra-Clone.git
   ```
2. Open `index.html` in a browser.

An internet connection is needed for the icons.

## What I learned

- One missing `>` can change the structure of the whole page.
- When two CSS selectors are equally specific, the later rule wins, so the order of stylesheet links matters.
- A small typo, such as `3-px` or a misspelled class name, makes CSS skip the rule without any error.
- Icon names in the Google Fonts link must be listed in alphabetical order.

## What I would add next

- A responsive layout for phones and tablets using media queries
- More footer columns
- JavaScript for a working wishlist and bag

## Disclaimer

This project is only for learning and interview practice. It is not affiliated with or endorsed by Myntra. The Myntra name, logo and images belong to their respective owners.

## License

The code is released under the [MIT License](LICENSE). The license does not cover the Myntra name, logo or images.

## Author

**Munna Chowhan** · [GitHub](https://github.com/chowhanm25)
