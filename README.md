# 📝 Quiet Notes

*a small, slow blog*

**Live site:** https://godfrey-scwt.github.io/godfrey.scwt/

## Description

Quiet Notes is a small, personal blog where I write about whatever is on my mind: things I'm learning, questions I'm sitting with, and the occasional small idea worth writing down before it disappears. There's no fixed topic and no posting schedule. I'd rather write one true sentence a month than ten hollow ones a week.

The site is hand-coded (not built from a template) and hosted for free on GitHub Pages.

## Features

- Clean, minimal, dark-themed reading experience
- Writing index grouped by year
- Individual post pages with date and reading time
- About page
- Responsive layout that works well on mobile
- Pure HTML and CSS, with no frameworks or build tools

## Tech Stack

- HTML5
- CSS3
- GitHub Pages (hosting)

## Project Structure

```
.
├── index.html          # Home page with the list of all writings
├── about.html          # About page
├── *.html              # One HTML file per blog post
├── docs.txt            # Notes
└── README.md
```

## How to Run

This is a static site, so there is nothing to install or build.

1. Clone the repository:

   ```bash
   git clone https://github.com/godfrey-scwt/godfrey.scwt.git
   ```

2. Move into the project folder:

   ```bash
   cd godfrey.scwt
   ```

3. Open `index.html` in your browser by double-clicking it.

   Or, to serve it locally (requires Python 3):

   ```bash
   python -m http.server 8000
   ```

   Then visit `http://localhost:8000` in your browser.

## Deployment

The site is deployed automatically with **GitHub Pages**. Every push to the `main` branch updates the live site.

## Contributing

This is a personal blog and all writing is authored and edited solely by me, so I'm not accepting pull requests or edits to the posts. You're welcome to read, share, and get in touch through the About page.

## Author

**Godfrey** — [GitHub](https://github.com/godfrey-scwt)

## Copyright

© 2026 Godfrey. All blog content is my own writing. Please don't republish it without permission.
