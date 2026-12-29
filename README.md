# Frontend Mentor - Grid landing page solution

This is a solution to the [Grid landing page challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/grid-landing-page). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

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
- [Acknowledgments](#acknowledgments)

## Overview

### The challenge

Users should be able to:

- View the optimal layout for the page depending on their device's screen size
- See hover and focus states for all interactive elements on the page
- Open and close the navigation menu at any screen size (optional JavaScript)

### Screenshot

Here is a screenshot of the page:

![](./design/grid-landing-page-desktop-screenshot.jpg)

### Links

- Solution URL: [Add solution URL here](https://your-solution-url.com)
- Live Site URL: [Add live site URL here](https://your-live-site-url.com)

## My process

First, deal with HTML: set the text into the paragraph tags, into headings, split up the page into header/footer/main, create divs for the stat cards
Second, style with CSS: set the general body colours and typography, then deal with menu and stat cards
Third, add functionality with JS: animations on the stat cards, fetching data from JSON file, enabling the 'prefers-reduced-motion'

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- CSS Grid
- Mobile-first workflow

### What I learned

I learned about hamburger menu (creating, hiding it, opening it) and using @font-face instead of writing the google font into the HTML tag.

```css
body:has(.menu[open]) main,
body:has(.menu[open]) footer {
    filter: brightness(0.75);
} /*darken the body when menu is open*/

body:has(.menu[open]) header {
    background-color: #4169FF;
} /*lighten the header when menu is open*/

.menu[open] ul {
    transform: translateX(0);
}

.menu {
    position: relative;
    z-index: 100;
}

.menu a {
    color: white; 
    text-decoration: none;
    font-size: 30px;
} /*white hyperlinks*/

.menu a:hover {
    text-decoration: underline;
} /*underline on hover*/

.hamburger {
    display: flex; 
    flex-direction: column; 
    justify-content: center; 
    gap: 6px; 
    cursor: pointer; 
    list-style: none;
    position: relative;
    z-index: 102;
}

.hamburger::-webkit-details-marker {
    display: none;
} /*hide the details*/

.hamburger span {
    display: block; 
    width: 20px; 
    height: 2px; 
    background-color: white;
    transition: transform 0.3s ease;
}

.menu[open] .hamburger span:first-child {
    transform: translateY(4px) rotate(45deg);
} /*hamburger becomes X*/

.menu[open] .hamburger span:last-child {
    transform: translateY(-4px) rotate(-45deg);
} /*hamburger becomes X*/
```

### Continued development

I would like to practice more JS as it relates to web page functionality and more CSS Grid.

### AI Collaboration

I used Copilot to debug code and ask it for examples of the new topics in the challenges (I wanted to do them to learn).

**Note: Delete this note and the content above if you didn't use AI, or replace with your own experience.**

## Author

- Frontend Mentor - [@Anewwebdev](https://www.frontendmentor.io/profile/anewwebdev)
