# Bento Grid

A responsive social media marketing landing page built as a solution to the Frontend Mentor Bento Grid UI challenge.

The project recreates a modern bento-style layout focused on social media growth, AI-assisted content creation, audience growth, scheduling, and multi-platform management across desktop, tablet, and mobile screen sizes.

---

## Table of Contents

- [Overview](#overview)
  - [The Challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My Process](#my-process)
  - [Built with](#built-with)
  - [Technical Highlights](#technical-highlights)
  - [What I Learned](#what-i-learned)
  - [Continued Development](#continued-development)
  - [Useful Resources](#useful-resources)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)

---

# Overview

## The Challenge

The goal of this project was to build a responsive bento-style social media marketing interface that presents a collection of promotional cards focused on AI, content creation, scheduling, audience growth, and social media management.

The interface needed to:

- Recreate the provided Frontend Mentor design
- Organize content into a structured bento grid
- Maintain the visual hierarchy of the original desktop design
- Reflow the layout for tablet and mobile screen sizes
- Move the sidebar content below the main content at tablet widths
- Transition the card layout from multiple columns to a single column on smaller screens
- Preserve the clipped image treatments used by the original design
- Maintain consistent typography, spacing, colors, and card styling

## Screenshot

![Bento Grid UI](./images/screenshot.png)

## Links

- Solution URL: [GitHub Repository](https://github.com/dlewisSTL/Bento-Grid)
- Live Site URL: [Live Demo](https://browser-extension-manager-eight-eta.vercel.app)

---

# My Process

## Built with

- Semantic HTML5 markup
- CSS custom properties
- CSS Flexbox
- CSS Grid
- Responsive design
- CSS media queries
- Responsive grid sizing with `minmax()`
- Local font files
- WebP image assets
- CSS transitions
- CSS hover effects

## Technical Highlights

- Built the interface using semantic HTML5 `<main>` and `<article>` elements
- Organized the page into reusable layout groups for the main content and sidebar
- Used CSS Grid to recreate the desktop bento layout
- Used Flexbox for card-level content alignment and responsive rearrangement
- Used CSS custom properties for colors, spacing, and border-radius values
- Created responsive breakpoints for desktop, tablet, and mobile layouts
- Repositioned the sidebar beneath the main content at tablet widths
- Changed multi-column card groups into a single-column layout on smaller screens
- Used minmax() and flexible grid tracks to allow grid columns to progressively shrink before transitioning to fewer columns at smaller breakpoints.
- Preserved intentionally clipped illustrations using overflow control
- Used `object-fit: cover` for responsive image rendering
- Added subtle card elevation on hover using `transform` and `box-shadow`
- Added `prefers-reduced-motion` support to reduce animation and transition effects for users who request reduced motion
- Loaded the DM Sans font locally using `@font-face`

---

## What I Learned

This project helped strengthen my understanding of responsive CSS layout, particularly when working with complex bento-style designs that need to preserve a specific visual hierarchy across multiple viewport sizes.

Some of the main concepts I practiced:

### CSS Grid Layout

I used CSS Grid to create the primary desktop structure and control the placement and sizing of individual cards.

This included:

- Defining explicit grid tracks for the desktop design
- Using `grid-column` and `grid-row` placement
- Spanning cards across multiple columns
- Rearranging cards at different breakpoints
- Moving from fixed desktop dimensions toward flexible responsive tracks

### Responsive Layout Strategy

One of the biggest challenges was translating a fixed desktop mockup into a fluid responsive layout.

I practiced progressively changing the layout at different viewport sizes:

- Desktop: two major layout areas with a sidebar
- Tablet: sidebar moves below the main content
- Smaller tablet: card groups transition into fewer columns
- Mobile: card groups become a single column

Rather than simply scaling the entire desktop layout down, the responsive design changes the structure of the grid to better match the intended mobile composition.

### Handling Overflow and Clipped Images

Several illustrations in the design intentionally extend beyond their card boundaries.

I practiced using:

- `overflow-x: hidden`
- Fixed illustration dimensions and controlled overflow where required by the design
- `flex-shrink: 0`
- Responsive image sizing
- `object-fit: cover`

This helped preserve the visual treatment of the original mockup while preventing illustrations from creating unwanted horizontal overflow.

### Responsive Grid Sizing

I experimented with flexible grid tracks such as:

```css
grid-template-columns: repeat(auto-fit, minmax(340px, 1fr));
```

and:

```css
grid-template-columns: minmax(0, 1fr);
```

This helped me understand the difference between allowing grid columns to wrap naturally and allowing an individual grid track to shrink within its available space.

### Hover States and Visual Feedback

The cards are informational rather than interactive controls, so I avoided using `cursor: pointer`.

Instead, I used a subtle hover treatment to give the interface a little more depth:

- Slight upward translation
- Soft box shadow
- Short CSS transition

This provides visual polish without incorrectly suggesting that the cards are clickable.

### Responsive Typography

I practiced adjusting typography at different breakpoints rather than relying entirely on desktop font sizes.

This included:

- Reducing heading sizes
- Adjusting line heights
- Adjusting letter spacing
- Allowing headings to reflow naturally within narrower cards
- Preserving the visual hierarchy of the original design

---

## Continued development

Future improvements I would like to explore:

- Perform additional accessibility testing across browsers and devices
- Further refine responsive sizing between major breakpoints
- Test the layout on a wider range of real mobile devices
- Explore additional subtle micro-interactions while keeping the informational cards non-interactive
- Optimize image assets for performance
- Add a production deployment and custom project URL
- Compare the implementation against the original Frontend Mentor design at additional viewport sizes
- Rebuild selected components using React and TypeScript as a future learning exercise

---

## Useful resources

- [Frontend Mentor](https://www.frontendmentor.io/) - Provided the design challenge and project requirements.

- [MDN Web Docs](https://developer.mozilla.org/) - Used as a reference for HTML, CSS Grid, Flexbox, media queries, overflow, and responsive layout behavior.

- [CSS-Tricks](https://css-tricks.com/) - Helpful reference for CSS Grid, Flexbox, and responsive layout techniques.

---

## AI Collaboration

I used ChatGPT as an AI development assistant throughout this project.

AI was used for:

- Reviewing HTML structure
- Reviewing CSS architecture
- Troubleshooting CSS Grid behavior
- Discussing responsive breakpoint strategies
- Debugging grid overflow issues
- Exploring flexible `minmax()` and `auto-fit` layouts
- Discussing clipped image behavior
- Reviewing responsive desktop, tablet, and mobile layouts
- Discussing hover states and interaction affordances
- Reviewing semantic HTML and CSS best practices
- Performing a final code review before completion

The development process remained hands-on, with AI acting as a collaboration and problem-solving tool rather than replacing implementation.

---

# Author

- Website - [Derek Lewis](https://derek-lewis.com/)
- Frontend Mentor - [@dlewisSTL](https://www.frontendmentor.io/profile/dlewisSTL)
