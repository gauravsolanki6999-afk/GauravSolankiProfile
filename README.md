# Gaurav Solanki — Personal Portfolio

An interactive, animation-rich personal portfolio website built with pure HTML, CSS, and JavaScript (zero build step or external dependencies).

## Highlights

- **Hero & Kinetic Typography**: Cursor-reactive constellation `<canvas>`, drifting ambient aurora orbs, gradient shimmer title, rotating focus statements, and 3D-tilt stat counters (`79%` SSC, `77.8%` HSC Commerce, `8 / 8` UCMAS Levels, `5` Languages).
- **Academic Timeline**: Interactive education history covering **BBA at Jai Hind College (2026 – Present)**, **HSC – Commerce at G.N. Khalsa College (77.8%, 2026)**, and **SSC at Modern English School (79%)** with scroll-driven timeline line drawing and shimmering score bars.
- **Consumer Court Advocacy**: Dedicated section highlighting real-world self-advocacy in Consumer Court with animated balancing scales, a 3-step case flow, and interactive skill tabs (*Documentation & Evidence*, *Analytical Reasoning*, *Persistence & Advocacy*).
- **Awards & Competitions**: Filterable showcase (`All`, `Major Awards`, `Math & Quiz`, `Language & Arts`) covering *Student of the Year – Primary Section*, *Student of the Year Award – LIC*, *UCMAS Mental Arithmetic (All 8 Levels)*, *SilverZone Mathematics Olympiad*, *Spell Bees*, *GK Quizzes*, *Essay/Drawing*, and *Chinmaya Geeta Chanting*.
- **30-Second Mental Arithmetic Sprint**: Playable timed math challenge inspired by UCMAS Level 8 with an animated SVG countdown ring, streak tracker, and Canvas confetti celebration.
- **Skills, MS-CIT & Languages**: Floating capability chips, MS-CIT certification badge, interactive 5-language proficiency explorer, light/dark theme toggle, and click-to-copy contact details.

## Repository Structure

```text
├── index.html                  # Main modular HTML entry point
├── styles.css                  # Editorial theme, animations, 3D tilt & responsive styles
├── app.js                      # Constellation canvas, scroll observer, filters & math sprint
├── netlify-upload/
│   └── index.html              # Single-file self-contained bundle (all CSS & JS inlined)
├── README.md                   # Project documentation
├── LICENSE                     # MIT License
└── .gitignore                  # Ignored OS / archive files
```

## Run Locally

Because this site uses zero build tools, you can open `index.html` directly in any browser or serve the folder with any static server:

```bash
# Using Python
python -m http.server 4173

# Or using Node.js
npx serve .
```

Then visit `http://localhost:4173/`.

## Deploy

### Option 1: GitHub Pages
1. Push this repository to GitHub (make sure `index.html`, `styles.css`, and `app.js` are in the root of your repository).
2. Open **Settings → Pages** in your GitHub repository.
3. Under **Source**, select **Deploy from a branch**, pick `main` and `/ (root)`, and click **Save**.

### Option 2: Netlify Drop
1. Visit [app.netlify.com/drop](https://app.netlify.com/drop).
2. Drag and drop the `netlify-upload/` folder (or the whole repository folder) onto the drop zone.
