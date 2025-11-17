# Frontend Mentor - Blog preview card solution

This is a solution to the [Blog preview card challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/blog-preview-card-ckPaj01IcS). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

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
- [Author](#author)

## Overview

### The challenge

Users should be able to:

- View a responsive blog preview card that displays article information
- See the proper layout and styling across different screen sizes (mobile: 375px, desktop: 1440px)
- Experience a clean and professional design with proper color scheme and typography
- See hover effects on interactive elements

### Screenshot

![Blog Preview Card Screenshot](./screenshot.jpg)

### Links

- Solution URL: [GitHub Repository](https://github.com/yourusername/blog-preview-card)
- Live Site URL: [Live Demo](https://your-live-site-url.com)

## My process

### Built with

- Semantic HTML5 markup (`<article>`, `<main>`, `<footer>`)
- CSS custom properties (CSS variables)
- Flexbox for layout and alignment
- Mobile-first workflow
- Responsive design with media queries
- Google Fonts - Figtree typeface
- CSS Box Shadow for depth effect

### What I learned

#### 1. Flexbox for Perfect Alignment

Working with Flexbox helped me achieve perfect alignment of the author information container. The key was understanding how `align-items: center` works within a flex container:

```css
.author-info {
  display: flex;
  align-items: center;
  gap: 12px;
}
```

This ensures the author name is vertically centered next to the profile image without any manual positioning.

#### 2. Box Shadow for Visual Depth

I learned how to create a professional shadow effect that gives the card a sense of depth:

```css
.blog-card {
  box-shadow: 8px 8px 0 hsl(0, 0%, 7%);
}
```

The shadow has:

- **8px offset** horizontally and vertically for the displaced effect
- **0 blur radius** for a sharp, modern look

#### 3. Semantic HTML Structure

Understanding the importance of semantic elements improved code quality:

```html
<article class="blog-card">
  <!-- Main content goes here -->
</article>
```

Using `<article>` instead of a generic `<div>` makes the code more meaningful and accessible.

#### 4. CSS Class Naming and Accuracy

A critical lesson was ensuring CSS class names match exactly between HTML and CSS. The author-info container required the correct class name to apply flexbox styling properly.

#### 5. Responsive Design with Media Queries

Creating layouts that work on both mobile (375px) and desktop (1440px) requires thoughtful breakpoints:

```css
@media (max-width: 375px) {
  .blog-card {
    padding: 20px;
  }
  .blog-title {
    font-size: 20px;
  }
}
```

### Continued development

- **Performance**: Optimize images and implement lazy loading for better performance
- **Dynamic Content**: Convert to a component-based system with multiple cards
- **Dark Mode**: Implement a theme toggle for dark/light mode

### Useful resources

- [MDN Web Docs - Flexbox Guide](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Flexible_Box_Layout) - Comprehensive reference for Flexbox
- [CSS-Tricks - A Complete Guide to Flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/) - Visual guide with examples
- [Box Shadow Generator](https://www.box-shadow.art/) - Interactive tool for creating shadow effects
- [Google Fonts - Figtree](https://fonts.google.com/specimen/Figtree) - Premium typeface used in the project
- [Frontend Mentor](https://www.frontendmentor.io/) - Platform providing professional design challenges

## Author

- Frontend Mentor - [zMyogg](https://www.frontendmentor.io/profile/zMyogg)
- GitHub - [zMyo-gg](https://github.com/zMyo-gg)
