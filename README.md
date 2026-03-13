# Tasty Responsive

A responsive remake of the [tasty.co](https://tasty.co) website, built for educational purposes. The project replicates the core layout of the Tasty recipe browsing experience and includes a mobile-responsive design optimized for iPhone 6/7/8 screen sizes (375px width).

## Features

- **Desktop layout** with a navigation header (Logo, Recipes, Cookbook, Ice Cream, Search), a featured recipe hero section, and a grid of recent recipe cards.
- **Mobile layout** (375px and below) that adapts the UI for smaller screens:
  - Hides the desktop navigation links and shows only the search bar.
  - Removes the hero/title section to prioritize recipe content.
  - Displays a fixed bottom navigation bar with Discover, My Recipes, and One Top icons.
  - Increases font sizes for better readability on small screens.
- **Fixed footer** on mobile with icon-based navigation using Font Awesome icons.

## Tech Stack

- **HTML5** -- semantic markup with viewport meta tag for responsive behavior.
- **SCSS / CSS3** -- styles written in SCSS (compiled to CSS), using Flexbox for layout and `@media` queries for responsiveness.
- **Font Awesome 4.7** -- icon library loaded via CDN for the mobile footer navigation icons.

## Project Structure

```
TastyResponsive/
├── index.html              # Main HTML page
└── styles/
    ├── style.scss          # SCSS source file (primary stylesheet)
    ├── style.css           # Compiled CSS output
    └── style.css.map       # Source map for SCSS-to-CSS debugging
```

## Getting Started

### Prerequisites

- A modern web browser (Chrome, Firefox, Safari, Edge).
- (Optional) A Sass compiler if you want to modify the SCSS source. You can install one via npm:
  ```bash
  npm install -g sass
  ```

### Running the Project

1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/TastyResponsive.git
   cd TastyResponsive
   ```
2. Open `index.html` in your browser:
   ```bash
   open index.html
   ```
   Or simply double-click the file in your file explorer.

3. To test the responsive mobile layout, open your browser's developer tools and toggle the device toolbar to **iPhone 6/7/8** (375px width).

### Editing Styles

If you modify `styles/style.scss`, recompile it to CSS:
```bash
sass styles/style.scss styles/style.css
```

## Responsive Breakpoints

| Breakpoint     | Behavior                                                                 |
|----------------|--------------------------------------------------------------------------|
| > 375px        | Full desktop layout with navigation bar, hero section, and recipe grid.  |
| <= 375px       | Mobile layout: search-only header, stacked recipe cards, fixed footer.   |

## License

This project is for educational purposes only. All recipe images are sourced from BuzzFeed/Tasty.
