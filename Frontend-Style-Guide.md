# Frontend Style Guide

Welcome to the **Tournament Management System** Frontend Style Guide. This document outlines the visual and interactive standards to ensure a consistent, modern, and dynamic user experience across the application. Adhering to this guide will help maintain design coherence, improve usability, and enhance the overall aesthetic appeal of the app.

![TournamentOrgaApp_icon](https://github.com/user-attachments/assets/69187972-4c60-46cf-81dd-9868e73c76d5)

---
## Table of Contents

1. [Color Palette](#color-palette)
2. [Typography](#typography)
3. [Spacing and Layout](#spacing-and-layout)
4. [Buttons](#buttons)
5. [Forms](#forms)
6. [Icons](#icons)
7. [Imagery](#imagery)
8. [Components](#components)
    - [Cards](#cards)
    - [Modals](#modals)
    - [Navigation](#navigation)
9. [Responsive Design](#responsive-design)
10. [Accessibility](#accessibility)
11. [Animations and Interactions](#animations-and-interactions)
12. [Branding Elements](#branding-elements)
13. [Best Practices](#best-practices)
14. [Resources](#resources)

---

## Color Palette

A well-defined color palette is essential for creating a visually appealing and cohesive design. Below are the primary and secondary colors used in the Tournament Management System:

| Color Name   | Usage                                     | Hex Code | RGB              |
|--------------|-------------------------------------------|----------|------------------|
| **Gold**     | Accent elements, highlights, buttons      | `#FFCC00` | rgb(255, 204, 0) |
| **Dark Blue**| Headers, navigation bars, primary text    | `#003399` | rgb(0, 51, 153)  |
| **Purple**   | Secondary accents, links, interactive elements | `#660099` | rgb(102, 0, 153) |
| **Light Blue**| Backgrounds, informational messages, hover states | `#00CCFF` | rgb(0, 204, 255) |
| **White**    | Backgrounds, text                          | `#FFFFFF` | rgb(255, 255, 255) |
| **Light Gray**| Borders, backgrounds, disabled states     | `#F2F2F2` | rgb(242, 242, 242) |
| **Dark Gray** | Text, icons                               | `#333333` | rgb(51, 51, 51)  |

### Color Usage Guidelines

- **Primary Colors**: Dark Blue and Gold are used for main elements like headers, buttons, and important highlights.
- **Secondary Colors**: Purple and Light Blue are used for secondary actions, links, and interactive elements.
- **Neutral Colors**: White, Light Gray, and Dark Gray are used for backgrounds, text, and less prominent elements.

### CSS Variables

To ensure consistency and ease of maintenance, define the color palette using CSS variables:

```css
:root {
  --color-gold: #FFCC00;
  --color-dark-blue: #003399;
  --color-purple: #660099;
  --color-light-blue: #00CCFF;
  --color-white: #FFFFFF;
  --color-light-gray: #F2F2F2;
  --color-dark-gray: #333333;
}
```

## Typography
Consistent typography enhances readability and creates a unified look across the application.

### Font Family
Primary Font: _Roboto_

```css
body {
  font-family: 'Roboto', sans-serif;
}
```

### Font Weights

| Weight   |      Usage    |
|----------|:-------------:|
| 400 |  Regular text |
| 500 |    Medium emphasis |
| 700 | Bold emphasis, headings |

### Font Sizes
Use a modular scale for consistency. Below is the recommended scale: