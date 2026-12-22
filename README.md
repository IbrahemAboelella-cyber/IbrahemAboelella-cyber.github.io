# Ibrahem Aboelella — portfolio site

One page. Plain HTML and CSS, no build step, no JavaScript framework. Served by GitHub Pages from this repository.

Live at **https://ibrahemaboelella-cyber.github.io/**

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole page: hero, about, education, certifications, work, skills, contact |
| `styles.css` | All styling, including the mobile layout and the print stylesheet |
| `geist-latin.woff2` | Body and heading typeface (Geist), self-hosted |
| `geistmono-latin.woff2` | Label and small-caps typeface (Geist Mono), self-hosted |
| `Ibrahem-Aboelella-CV.pdf` | The CV behind every Download CV button |

There are about 20 lines of inline JavaScript at the bottom of `index.html`. It does two things: fade sections in as they scroll into view, and add a background to the header once the page scrolls. With JavaScript off the page renders fully; sections simply appear without the fade.

## Editing

Everything is plain text. To change the wording, edit `index.html`. To change colour, type or spacing, edit the variables at the top of `styles.css`.

To publish a change, upload the edited file over the old one and commit. GitHub Pages redeploys in about a minute.

## Print

`styles.css` ends with a print stylesheet. Printing the page from a browser, or saving it as a PDF, produces a four-page A4 document: hero and about, then education and certifications, then work, then skills and contact. Colours are kept, so enable "background graphics" in the print dialog.

## Fonts

Geist and Geist Mono by Vercel, licensed under the SIL Open Font License 1.1. The `.woff2` files are the Latin subsets, committed to the repository so the page loads no third-party font service and works offline.
