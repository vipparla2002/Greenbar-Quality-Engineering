# Greenbar Quality Engineering

**Live site: https://vipparla2002.github.io/Greenbar-Quality-Engineering/**

## About the site

Greenbar Quality Engineering is a single-page website for freelance SDET and test automation services. It covers:

- **Services:** automation frameworks, API testing, CI/CD quality gates, AI-assisted test engineering, performance testing, and QA audits
- **Approach and work:** how the testing is done, selected projects, and links to public UI and API test demos
- **Engagements:** a flaky test fix-up, a test audit, a framework build, or an embedded SDET
- **Contact:** a short form that prepares a project request as an email

### Visit the site

Open the [live site](https://vipparla2002.github.io/Greenbar-Quality-Engineering/) in any modern browser, on desktop or mobile. There is nothing to install and no sign-in. There is also a [sample test audit report](https://vipparla2002.github.io/Greenbar-Quality-Engineering/sample-audit.html) for a fictional product.

## Source code

The site is plain HTML, CSS and JavaScript, with no framework and no build step. Node.js is used only for local development and automated checks.

### Tech stack

| Area | Tools |
|---|---|
| Site | HTML, CSS, JavaScript (type-checked with TypeScript) |
| Tests | Playwright, axe-core |
| Quality checks | html-validate, lychee (links), Lighthouse |
| CI/CD and hosting | GitHub Actions, GitHub Pages |

### File structure

```text
.
├── index.html               Main page: markup and styles
├── 404.html                 Page shown for missing URLs
├── sample-audit.html        Sample test audit report
├── robots.txt, sitemap.xml  Search engine files
├── assets/
│   ├── main.js              Page behaviour: contact form, analytics, animation
│   ├── favicon.svg          Browser tab icon
│   ├── og-image.png         Preview image for shared links
│   └── fonts/               Self-hosted fonts
├── tests/
│   └── site.spec.ts         Playwright and accessibility tests
├── scripts/
│   ├── copy-fonts.mjs       Copies fonts from the npm packages
│   └── og-image.mjs         Renders the preview image
├── .github/
│   ├── workflows/ci.yml     Checks and deployment
│   └── dependabot.yml       Dependency updates
├── playwright.config.ts     Test configuration
├── lighthouserc.json        Lighthouse score limits
├── .htmlvalidate.json       HTML lint rules
├── tsconfig.json            Type-checking configuration
└── package.json             Scripts and development dependencies
```

### Run locally

Requires [Node.js](https://nodejs.org) (CI uses version 22).

```bash
git clone https://github.com/vipparla2002/Greenbar-Quality-Engineering.git
cd Greenbar-Quality-Engineering
npm install
npm run serve
```

Then open http://127.0.0.1:4173.

### Test

```bash
npx playwright install chromium   # first time only
npm run check
```

| Command | What it does |
|---|---|
| `npm run check` | Runs the type check, HTML lint and all tests |
| `npm run typecheck` | Type-checks the JavaScript and tests |
| `npm run lint` | Validates the HTML pages |
| `npm test` | Runs the Playwright tests |
| `npm run test:ui` | Opens the tests in Playwright's UI mode |

The tests run on desktop and mobile sizes. They cover navigation, the contact form, page metadata, the 404 page, and WCAG 2.2 AA accessibility in light and dark mode.

### CI and deployment

[`ci.yml`](.github/workflows/ci.yml) runs the type check, HTML lint, tests, link check and Lighthouse on every pull request. A push to `main` assembles the site, fills in its public URL and deploys it to GitHub Pages.
