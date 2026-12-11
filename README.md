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
- [Acknowledgments](#acknowledgments)


## Overview

### Screenshot

![](./qr-code-desktop.png)
![](./qr-code-mobile.png)


### Links

- Solution URL: [Add solution URL here](https://your-solution-url.com)
- Live Site URL: [Add live site URL here](https://your-live-site-url.com)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- Mobile-first workflow

I followed the style guide provided with the challenge: Outfit font (weights 400 and 700), a 15px paragraph, and the slate colour palette — Slate 300 hsl(212, 45%, 89%) for the page background, Slate 900 hsl(218, 44%, 22%) for the heading, and Slate 500 hsl(216, 15%, 48%) for the text.

### What I learned

This project helped me practise the fundamentals from the first modules of my Scrimba path: writing the HTML structure first, then styling it step by step.

Centring the card with Flexbox was the part I was most proud of:


```css
body {
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  background-color: hsl(212, 45%, 89%);
}
```

I also paid attention to accessibility, which I am currently learning in the Accessible Development module: using a semantic structure with <main>, a clear heading hierarchy, and meaningful alternative text for the QR code image:

```html
<img src="./images/image-qr-code.png" alt="QR code to visit Frontend Mentor">
```

### Continued development

I want to keep building one Frontend Mentor challenge every week to turn the theory from Scrimba into real practice. Next, I will continue with the Accessible Development module, then Essential CSS Concepts, to get more comfortable with layout, spacing, and responsive design.


### Useful resources

- [Scrimba Frontend Developer Career Path](https://scrimba.com/) - The path I am following to learn HTML, CSS, JavaScript, and accessibility, module by module.
- [MDN Web Docs](https://developer.mozilla.org/fr/) - My reference when I need to check how a CSS property or an HTML element really works.


### AI Collaboration

I used Muse as a learning assistant during this project: to prepare the challenge the day before, and to help me write this README. I wrote the code myself, which was the whole point of this first personal project.

## Author

- Github - [@Erickaml-frontdev](https://github.com/Erickaml-frontdev)
- Frontend Mentor - [@Erickaml-frontdev](https://www.frontendmentor.io/profile/Erickaml-frontdev)


## Acknowledgments

This is where you can give a hat tip to anyone who helped you out on this project. Perhaps you worked in a team or got some inspiration from someone else's solution. This is the perfect place to give them some credit.

**Note: Delete this note and edit this section's content as necessary. If you completed this challenge by yourself, feel free to delete this section entirely.**
