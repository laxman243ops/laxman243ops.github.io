# laxman243ops.github.io

Animated personal portfolio for **Butcha Laxmana Rao** — Software Engineer, AI Data Analyst & AI Engineer. Static site for GitHub Pages: just `index.html`, `style.css` and vanilla JS. No build step, no framework.

**Live site:** <https://laxman243ops.github.io>

## Files

```
.
├── index.html      → content, data (skills, projects, certifications) and animation JS
├── style.css       → design system and animations
├── dpe.jpg         → hero portrait
├── background.jpeg → about-section photo
└── README.md
```

## Animations

- Hero code cell that types itself out, then reveals the profile output
- Spinning gradient ring around the portrait, looping role typewriter, animated stat counters
- Floating particle network, drifting aurora glow and a cursor-following light
- Scroll progress bar, scroll-reveal sections, active nav highlighting
- Scrolling skills marquee, timeline line that fills as you scroll
- Project cards with 3D tilt and a mouse spotlight
- Fully responsive and respects `prefers-reduced-motion`

## Editing content

Skills, projects and certifications are plain arrays near the top of the `<script>` in `index.html` (`skills`, `projects`, `certs`). Edit them there. Replace the project repository links with direct repo URLs once available.

## Run locally

```
python3 -m http.server 8000
```
Then open <http://localhost:8000>.
