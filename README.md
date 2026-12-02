# Frontend Mentor - Skilled e-learning landing page solution

This is a solution to the [Skilled e-learning landing page challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/skilled-elearning-landing-page-S1ObDrZ8q). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)

## Overview

### The challenge

Users should be able to:

- View the optimal layout depending on their device's screen size
- See hover states for interactive elements

### Screenshot

![Desktop (1440px) screenshot of the Skilled landing page](./screenshot.jpg)

### Links

- Solution URL: [GitHub repository](https://github.com/jonghwascript/skilled-elearning-landing-page)
- Live Site URL: [GitHub Pages](https://jonghwascript.github.io/skilled-elearning-landing-page/)

## My process

### Built with

- Semantic HTML5 markup (`header`, `main`, `section`, `footer`, `ul`/`li` for the course cards)
- CSS custom properties as design tokens (colors, spacing, font sizes, radius, shadow)
- Flexbox
- CSS Grid
- Mobile-first workflow with `em` breakpoints (`48em` tablet, `64em` desktop)
- `<picture>` with `media` sources for the mobile / tablet / desktop hero images
- BEM-style class names (`c-hero__image`, `c-content__card`, …)

### What I learned

**1. Keep the content at 1120px, but never let it touch the screen edge**

At first I used a fixed `padding-inline: 160px` on desktop. It matched the 1440px design, but at 1024px the content became too narrow and the header touched the edges. `max()` solved both cases with one line:

```css
.c-header,
.c-main {
  width: 100%;
  /* 1440px screen: (1440 - 1120) / 2 = 160px, 1024px screen: at least 44px */
  padding-inline: max(var(--space-550), (100% - 1120px) / 2);
}
```

**2. Scale the hero image with the screen**

The desktop hero image is 1046px wide and moved up by 312px in the design. To keep it from being cut off on smaller desktop screens, both values shrink in proportion to the 1440px design:

```css
.c-hero__image {
  width: min(1046px, 100vw * 1046 / 1440);
  margin-block-start: max(-312px, 100vw * -312 / 1440);
}
```

`overflow-x: clip` on `main` cuts off the part of the image that goes past the screen, without creating a horizontal scrollbar.

**3. Push the card link to the bottom**

Cards in the same row have different text lengths. Making the card a flex column and giving the link `margin-block-start: auto` lines up every "Get Started" link at the bottom.

```css
.c-content__link {
  margin-block-start: auto; /* takes all the free space above the link */
  align-self: flex-start;   /* keeps the click area as wide as the text */
}
```

**4. Let list items join the parent grid**

On tablet and desktop the "Check out our most popular courses!" title and the five course cards share one grid. `display: contents` on the `ul` lets each `li` become a grid item, while the list semantics stay in the HTML.

**5. Small cleanups inspired by _Refactoring UI_**

- Replaced hard-coded sizes with tokens (`--space-*`, `--font-size-*`, `--radius-card`, `--shadow-sm`).
- Added a visible `:focus-visible` outline so keyboard users can see where they are.

### Continued development

- **Color contrast**: The grey description text (3.57:1) and the pink card links (3.44:1) are below the WCAG 4.5:1 guideline for normal text, and the button hover states make the white text even harder to read. I kept them to match the design, but I want to handle contrast better in future projects.
- **Responsive images**: The `<picture>` element only uses PNG at 1x. Next time I want to add the WEBP and `@2x` versions with `srcset`.
- **Fewer magic numbers**: Some values like `110.5px` and the hero image offsets come straight from the design. I'd like to find layouts that need fewer of these.

### Useful resources

- [MDN - Responsive images](https://developer.mozilla.org/en-US/docs/Learn/HTML/Multimedia_and_embedding/Responsive_images) - How `<picture>` and `media` choose an image per screen size.
- [MDN - max()](https://developer.mozilla.org/en-US/docs/Web/CSS/max) - Used for the fluid side padding.
- [MDN - :focus-visible](https://developer.mozilla.org/en-US/docs/Web/CSS/:focus-visible) - Showing focus outlines only for keyboard users.
- [Refactoring UI](https://www.refactoringui.com/) - Ideas for spacing / type scales and shadows.

### AI Collaboration

I used **Claude Code** (in VS Code) as a pair programmer.

- **How I used it**: Calculating element positions from Figma values, reviewing my CSS, fixing layout bugs (like the 1024px breakpoint), refactoring values into tokens, writing commit messages, and setting up GitHub Pages.
- **What worked well**: Asking it to fix one thing at a time and explain _why_, then checking the result in the browser myself before committing.
- **What didn't**: It sometimes needed the exact Figma numbers from me. It can't see the design file, so I had to measure and pass along the values.

## Author

- GitHub - [@jonghwascript](https://github.com/jonghwascript)
