# LearnVerse - Responsive E-Learning Website

A responsive e-learning frontend project built with native HTML, CSS, and JavaScript.

## Features

- Dark mode by default with light mode toggle
- Responsive layout for desktop, tablet, and mobile
- Filterable and searchable course catalog
- Individual course detail page with:
  - Query-based course loading (`course.html?id=...`)
  - Tabbed content (Overview, Curriculum, Instructor, Reviews)
  - Curriculum accordion
  - Related courses section
- Persistent wishlist, enrollments, and recently viewed courses (localStorage)
- Catalog sorting and wishlist-only filtering
- Animated stats counter, scroll reveal effects, FAQ accordion, and mobile navigation menu

## Tech Stack

- HTML5
- CSS3 (modular architecture)
- Vanilla JavaScript (no frameworks)

## Project Structure

```text
.
├── index.html
├── course.html
├── css/
│   ├── variables.css
│   ├── base.css
│   ├── layout.css
│   ├── components.css
│   ├── sections.css
│   └── responsive.css
└── js/
    ├── app.js
    ├── navigation.js
    ├── platform.js
    ├── courses.js
    └── course-detail.js
```

## Run Locally

Open `index.html` directly, or serve the directory:

```bash
npx -y serve .
```

Then open the local URL printed in your terminal.
