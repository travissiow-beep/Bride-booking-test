# Blush & Gold Bridal Photography

A one-page bridal photography website with packages, a gallery and a booking enquiry form.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-222222?style=flat-square&logo=githubpages&logoColor=white)

## About this project

This is a pilot site for a training activity, built as a single `index.html` file with plain HTML, CSS and JavaScript, and no build step. It has About, Packages, Gallery, Booking Enquiry and Contact sections, a mobile menu, and a booking form that checks every field in the browser. The form does not send data anywhere: when all fields pass, it shows a thank-you message and clears itself. All business details, prices and photos are placeholders, and a GitHub Actions workflow publishes the site to GitHub Pages on every push to `main`.

## File structure

```
.
├── index.html                    # The whole site: HTML, CSS and JavaScript
├── .github/
│   └── workflows/
│       └── deploy.yml            # Deploys the repo root to GitHub Pages
├── .claude/                      # Empty folders for Claude Code agents, commands, hooks and skills
├── .gitignore                    # Ignores .env, .mcp.json, node_modules/ and .DS_Store
└── README.md                     # This file
```

## How to run it

Clone the repository:

```bash
git clone https://github.com/travissiow-beep/Bride-booking-test.git
```

```bash
cd Bride-booking-test
```

Open `index.html` in your browser. On macOS:

```bash
open index.html
```

On Linux:

```bash
xdg-open index.html
```

On Windows:

```bash
start index.html
```

An internet connection is needed for the Google Fonts and the placeholder photos from picsum.photos.
