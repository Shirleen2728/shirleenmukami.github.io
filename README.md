# Shirleen Mukami | Portfolio

A dark-themed, responsive developer portfolio site built with plain HTML, CSS, and JavaScript.

## Structure

```
portfolio/
├── index.html      Main page (nav, hero, about, skills, projects, contact, footer)
├── style.css        All styling — dark theme by default with a light-mode toggle
├── script.js         Theme toggle, mobile menu, smooth scroll, skill bar animation, contact form
├── assets/
│   ├── icons/                     Put favicon.ico here (referenced in index.html <link rel="icon">)
│   ├── resume.pdf                 Your resume — powers the "Download CV" button in the hero
│   └── recommendation-letter.pdf  Your industrial attachment recommendation letter
└── README.md
```

## Running it locally

No build step needed — it's static HTML/CSS/JS.

- **Quickest:** double-click `index.html` to open it in your browser.
- **Recommended (fixes some relative-path quirks):** serve it locally, e.g.
  ```bash
  cd portfolio
  python3 -m http.server 8000
  ```
  then visit `http://localhost:8000`.

## Things to finish before publishing

- [ ] **Update `assets/resume.pdf`** whenever your resume changes — the filename stays the same, so you can just overwrite it
- [ ] Add `assets/icons/favicon.ico` (or update the `<link rel="icon">` path in `index.html`, or remove that line)
- [ ] Point the "Code" links on each project card to the *specific* repo for that project (they currently all link to your GitHub profile: `github.com/Shirleen2728`)
- [ ] Add live demo links to project cards if any of the three projects (Online Shop, Flutter app, Calculator) are deployed somewhere
- [ ] Double-check the LinkedIn URL (`linkedin.com/in/Shirleen-Mukami`) — LinkedIn profile URLs are case- and format-sensitive, so confirm it matches your real profile link exactly
- [ ] Swap the `<i class="fas fa-user-circle">` hero placeholder for a real photo if you'd like — replace the icon with an `<img>` tag inside `.image-placeholder`

## What's included from your resume & recommendation letter

- **About / Education / Experience**: Diploma + Certificate in Computer Science, Student Software Developer role, and your IT industrial attachment at Meru Central Coffee Co-operative Union
- **Skills**: pulled directly from your resume (Python, JavaScript, C++, Dart, Java, SQL/MySQL, HTML/CSS, Node.js, Flutter, MongoDB, XAMPP, plus soft skills)
- **Projects**: your three real personal projects — Online Shop, Flutter Mobile Application, Calculator Web Application
- **New "What My Supervisors Say" section**: a summary of your industrial attachment recommendation letter, with a link to the full PDF
- **Social links**: GitHub, LinkedIn, X (Twitter), Instagram, and email, matching what's on your resume

## Notes on the design

- Dark mode is the default; clicking the moon/sun icon in the nav switches to a light theme (saved in `localStorage`).
- Skill progress bars animate in as you scroll to that section.
- The floating "code card" in the hero and the numbered project badges (01/02/03) are pure CSS/HTML — no images required.
- `GITHUB_USERNAME` at the top of `script.js` is set to `Shirleen2728`; the GitHub API URL there is defined but not yet wired up to render repos on the page — that's a next step if you want to pull live GitHub project data.
