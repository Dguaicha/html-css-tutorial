# Frontend Mentor - QR code component solution

This is a solution to the [QR code component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/qr-code-component-iux_sIO_H). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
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

A simple, clean QR code component built with semantic HTML and CSS. The card displays a QR code image with descriptive text about Frontend Mentor, centered on the page with a modern design aesthetic.

## Screenshot of solution

![QR code component screenshot](./screenshot.jpg)

### Links

Open `index.html` in a browser to view the project locally. It has not been
deployed yet.

## My process

### Built with

- Semantic HTML5 markup
- CSS Grid layout and responsive sizing
- Mobile-first responsive design
- Google Fonts (Outfit font family)
- CSS box-shadow for depth and visual hierarchy

### What I learned

This project deepened my understanding of HTML and CSS fundamentals:

**HTML Structure & Semantic Markup:**
```html
<main id="qr-container">
  <img src="images/image-qr-code.png" alt="QR code linking to Frontend Mentor">
  <h1>Improve your front-end skills by building projects</h1>
  <p>Scan the QR code to visit Frontend Mentor and take your coding skills to the next level.</p>
</main>
```

Using a main landmark and a clear heading makes the page easier to navigate.
The QR image has alternative text describing where it leads.

**CSS Styling & Layout:**
```css
body {
  display: grid;
  min-height: 100vh;
  place-items: center;
}
```

I practiced using CSS Grid to center a card and constraining its width without
fixing its height, so its content can adapt to smaller viewports.

### Continued development

Areas to focus on in future projects:
- Advanced CSS techniques (Grid layouts, custom properties/variables, animations)
- Responsive design patterns (media queries, mobile-first approach refinement)
- Accessibility improvements (ARIA labels, focus states, keyboard navigation)
- CSS preprocessors (SCSS/SASS) for more maintainable stylesheets
- JavaScript interactivity and dynamic content

### Useful resources

- [MDN Web Docs - CSS Box Model](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Box_Model) - Helped me understand spacing and layout
- [MDN Web Docs - CSS Grid](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_grid_layout) - A guide to grid layout
- [Frontend Mentor](https://www.frontendmentor.io/) - Excellent platform for building real-world projects

### AI Collaboration

I used GitHub Copilot and Claude during this project:

- **Copilot** helped with code completion and generating CSS boilerplate quickly
- **Claude** provided detailed explanations of HTML structure best practices and CSS alignment techniques
- Both tools accelerated the development process by providing instant suggestions and explanations
- Working with AI assistants reinforced the importance of writing clear, semantic code that's easy for both humans and AI to understand

## Author

- Frontend Mentor - [@Dguaicha](https://www.frontendmentor.io/profile/Dguaicha)
- GitHub - [@Dguaicha](https://github.com/Dguaicha)
