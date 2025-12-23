# Amna Tahir — Personal Portfolio

A single-page personal portfolio website for **Amna Tahir**, a Full-Stack Developer
& AI Systems Engineer. Built with vanilla HTML, CSS, and JavaScript — no build step,
no frameworks, no dependencies. Just open it in a browser.

🔗 **Live site:** https://amnaatahir.github.io

## About

The site is intentionally a single self-contained `index.html` file with embedded
CSS and JavaScript. This keeps the portfolio dependency-free and trivially
deployable to GitHub Pages.

Design highlights:

- Editorial, magazine-inspired layout with a warm rose-and-cream palette
- Custom animated cursor and a soft falling-petal particle canvas
- Scroll-reveal animations via `IntersectionObserver`
- Active-section nav highlighting and smooth scrolling
- Fully responsive (mobile breakpoint at 900px)

## Sections

| Section | Description |
| --- | --- |
| **Home / Hero** | Name, title, intro, key stats, and a profile card |
| **About** | Background, education, skills, and achievements |
| **Services** | Six service offerings (web, GPU/HPC, AI, databases, backend, UI/UX) |
| **Experience** | Internship timeline (Ministry of Law & Justice, Developers Hub) |
| **Projects** | Featured projects (CUDA, parallel SSSP, self-driving AI, library system) |
| **Contact** | Email, phone, GitHub, LinkedIn, and quick facts |

## Local Preview

No tooling required. Either:

```bash
# Option 1 — just open the file
open index.html        # macOS
start index.html       # Windows

# Option 2 — serve locally (nicer for absolute paths / 404 testing)
python -m http.server 8000
# then visit http://localhost:8000
```

## Deployment (GitHub Pages)

This repository is named `amnaatahir.github.io`, which makes it a
[GitHub Pages user site](https://docs.github.com/en/pages). Deployment is
automatic:

1. Push to the `main` branch.
2. In **Settings → Pages**, set the source to the `main` branch, root (`/`).
3. The site goes live at `https://amnaatahir.github.io`.

Because everything is static, there is no build step — GitHub Pages serves
`index.html` directly.

## License

Released under the [MIT License](LICENSE). © 2025 Amna Tahir.
