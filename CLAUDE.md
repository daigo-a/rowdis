# CLAUDE.md

## Project Overview

**rowdis** is a static HTML/CSS landing page — a clone/study project of [Progate](https://prog-8.com/), an online programming education platform. The site is written in Japanese and English, featuring a hero banner, course catalog, and call-to-action sections.

There is no backend, no build system, and no JavaScript application code. The page is served as static files.

## Repository Structure

```
rowdis/
├── index.html       # Main HTML page (single-page landing site)
├── stylesheet.css   # All styles for the page
├── top.png          # Hero background image (1024x576)
└── README.md        # Minimal project readme
```

## Tech Stack

- **HTML5** — semantic markup, viewport meta tag for responsiveness
- **CSS3** — responsive design with media queries, float-based grid layout
- **Font Awesome 4.7.0** — loaded via CDN for social media icons (Facebook, Twitter) and mobile menu icon

No JavaScript files exist in the project. No package manager or build tool is used.

## Development Workflow

### Running Locally

Open `index.html` directly in a browser, or use any static file server:

```sh
# Python
python3 -m http.server 8000

# Node.js (npx)
npx serve .
```

### No Build Step

There is no compilation, bundling, or preprocessing. Edit files directly and refresh the browser.

### No Tests

No test framework or test files exist.

### No CI/CD

No GitHub Actions, workflows, or deployment pipelines are configured.

## Key Conventions

### HTML (`index.html`)

- Page sections follow a wrapper pattern: `.top-wrapper`, `.lesson-wrapper`, `.message-wrapper`, `footer`
- Each wrapper contains a `.container` div for consistent padding
- External images are loaded from `prog-8.com` (course icons, logos)
- Navigation uses `<header>` with `.header-left` (logo) and `.header-right` (nav links)

### CSS (`stylesheet.css`)

- Global `box-sizing: border-box` reset on `*`
- Body font: `"Hiragino Kaku Gothic ProN"` (Japanese font)
- Layout uses `float: left` with percentage widths for the lesson grid (4 columns at 25%)
- `.container` provides horizontal padding (`0 15px`) — no max-width is set
- `.btn` class is the base button style; variants: `.signup`, `.facebook`, `.twitter`, `.message`
- Hover effects use `opacity` transitions
- The `.message` button has a 3D press effect using `box-shadow` and `:active` state

### Responsive Breakpoints

| Breakpoint | Changes |
|------------|---------|
| `max-width: 1000px` | Lessons become 2-column (50%), footer centered |
| `max-width: 750px` | Smaller headings |
| `max-width: 670px` | Mobile layout — nav links hidden, hamburger icon shown, lessons become single column, buttons full-width |

### Color Palette

| Color | Usage |
|-------|-------|
| `rgba(34,49,52,0.9)` | Header background |
| `#239b76` | Signup button |
| `#3b5998` | Facebook button |
| `#55acee` | Twitter button |
| `#5dca88` | CTA "message" button |
| `#1a7940` | CTA button shadow |
| `#f7f7f7` | Lesson section background |
| `#5f5d60` | Heading text |
| `#b3aeb5` | Secondary/muted text |

## External Dependencies

All loaded via CDN — no local package management:

- **Font Awesome 4.7.0**: `https://maxcdn.bootstrapcdn.com/font-awesome/4.7.0/css/font-awesome.min.css`
- **Images from prog-8.com**: Logo, course icons, footer logo

## Notes for AI Assistants

- This is a learning/study project. Keep changes simple and aligned with the educational context.
- No build tools, linters, or formatters are configured — do not introduce them unless explicitly requested.
- The CSS uses floats for layout (not Flexbox/Grid). Maintain consistency unless a migration is requested.
- Text content is bilingual (Japanese and English). Preserve both languages when editing content.
- The `.clear` div after `.lessons` is used to clear floats — do not remove it without switching the layout system.
- There is no `.gitignore` file. Be cautious about adding generated files.
