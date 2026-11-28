Jabesh Daniel Ranjan J – Portfolio
A single-page personal portfolio for a B.E. Computer Science and Engineering student, built with plain HTML, CSS and JavaScript. No frameworks, no build step, no dependencies to install.
What's on the page
Hero with an interactive compass whose needle follows your cursor or finger
About and achievements
Project: Civic Compass
Internships: TechVedhu and Weboin
Education with CGPA and school percentages
Skills and certifications
Contact with email, LinkedIn and GitHub
Run it locally
Open `index.html` in any modern browser. That's it.
To serve it over a local server instead:
```bash
python -m http.server 8000
```
Then visit `http://localhost:8000`.
Project structure
```
.
├── index.html   # the whole site: markup, styles and script
└── README.md
```
Customize
All content lives in `index.html`.
To change	Look for
Colors	The `:root` block at the top of the `<style>` tag (`--bg`, `--text`, `--gold`, and so on)
Fonts	The Google Fonts `<link>` in `<head>` and the `font-family` rules (Fraunces and Schibsted Grotesk)
Text and sections	The matching `<section id="...">` in the body
Contact links	The `#contact` section
To add a new project, copy the `<article class="glass">` block inside `#projects` and edit its text. If you have a live demo or repo link for Civic Compass, add it as a `.btn` link below its tags.
The page uses the dark theme by default and switches to a light theme when the visitor's system is set to light mode.
Browser support
Current versions of Chrome, Edge, Firefox and Safari. The page respects the reduced-motion setting by turning off the needle animation.
Credits
Fonts by Google Fonts: Fraunces and Schibsted Grotesk.
© Jabesh Daniel Ranjan J
