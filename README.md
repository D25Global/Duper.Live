# Duper Live

Duper Live is the public product website for the Duper app. It introduces the app's notes, planning, and finance tools, explains the core workflow, and links visitors to the official app releases.

## Website contents

The page is a responsive, single-page site with these sections:

- **Overview:** a summary of Duper and its notes, tasks, health, and money features.
- **Highlights:** privacy controls, reminders, and a clear view of income and expenses.
- **Services:** Secure Notes, Smart Planner, and Financial Manager.
- **How it works:** download and personalise the app, add notes/tasks/transactions, and use the home screen to stay on track.
- **Reviews:** sample testimonials displayed on the landing page.
- **Download and contact:** links to Duper releases, support contact details, the issue tracker, and D25Global profiles.

The site also includes a light/dark theme toggle, scroll-triggered entrance animations, reduced-motion support, and responsive layouts for mobile screens.

## Project files

| File | Purpose |
| --- | --- |
| `index.html` | Main website entry point. Contains the page markup, styles, and interactive JavaScript. |
| `logo.webp` | Duper logo used as the browser favicon and touch icon. |
| `Duper – Your whole day, in one app.html` | Standalone HTML copy retained in the repository. |

The main page is intentionally self-contained: it does not require a JavaScript framework, package manager, build step, or external runtime. The Manrope typeface is loaded from Google Fonts; the page otherwise works with system fonts if that service is unavailable.

## Preview locally

Serve the repository directory with any static HTTP server. For example, with Python 3:

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000> in a browser. Serving the page over HTTP is recommended over opening `index.html` directly so browser features behave consistently.

## Download Duper

The website's download buttons lead to the Duper app's official GitHub Releases page:

<https://github.com/D25Global/Duper/releases>

Visitors can select the current release and its available assets there. The destination is set in the `DOWNLOAD_URL` constant in `index.html`; update that value if the official download location changes.

## D25Global links

- **GitHub:** <https://github.com/D25Global>
- **Duper releases:** <https://github.com/D25Global/Duper/releases>
- **Report an issue:** <https://github.com/D25Global/Duper/issues>
- **Company website:** <https://www.linkedin.com/company/d25global>
- **Email:** [contact@d25.live](mailto:contact@d25.live)

These destinations are used in the site's footer and download calls to action.

## Updating the site

1. Edit `index.html` for the deployed website. Its styles and scripts are embedded in the file.
2. Keep the download constant and all visible download links pointed at the official Duper releases page.
3. Keep contact, company, and issue links aligned with the D25Global destinations above.
4. If changing the favicon, update `logo.webp` and the favicon links in the document `<head>`.
5. Preview the page with a local static server and check the layout at desktop and mobile widths.

There is no build or test command configured for this static site.
