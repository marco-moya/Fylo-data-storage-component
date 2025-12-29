# Frontend Mentor - Fylo data storage component solution

This is a solution to the [Fylo data storage component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/fylo-data-storage-component-1dZPRbV5n). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
- [Author](#author)

## Overview

### The challenge

Users should be able to:

- View the optimal layout for the site depending on their device's screen size

### Screenshot

![Solution mobile](./design/fylo-data-mobile.png)
![Solution mobile](./design/fylo-data-desktop.png)


### Links

- Solution URL: [Github](https://github.com/marco-moya/Fylo-data-storage-component)
- Live Site URL: [Github Pages](https://marco-moya.github.io/Fylo-data-storage-component)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties (CSS Variables)
- Flexbox
- Mobile-first workflow
- Custom font loading with @font-face
- CSS gradients and transforms
- Position absolute for floating elements
- Media queries for responsive design

### What I learned

Through this project, I strengthened my understanding of CSS custom properties and how to create smooth, responsive layouts. The main challenges I overcame include:

**1. Creating a custom progress bar with gradient fill:**
```css
.progress__fill {
  width: var(--value);
  height: 100%;
  background: linear-gradient(
    90deg,
    hsl(6, 100%, 80%),
    hsl(335, 100%, 65%)
  );
  border-radius: inherit;
  border: 3px solid var(--blue-950);
}
```

**2. Implementing a floating notification with arrow using CSS pseudo-elements:**
```css
.progress-bar__remaining::after {
  content: "";
  width: 0;
  height: 0;
  border: 24px solid transparent;
  border-right-color: #fff;
  position: absolute;
  right: 0;
  bottom: 0;
  transform: translate(0, 50%);
}
```

**3. Responsive layout transformation from vertical to horizontal:**
```html
<main class="storage-component">
  <section class="control-panel">
    <!-- Panel with rounded corner and action buttons -->
  </section>
  <section class="progress-bar">
    <!-- Progress indicator with floating notification -->
  </section>
</main>
```

## Author

- Frontend Mentor - [@marco-moya](https://www.frontendmentor.io/profile/marco-moya)
