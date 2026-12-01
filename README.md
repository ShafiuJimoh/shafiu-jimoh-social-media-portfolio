# Shafiu Jimoh — Social Media Manager Portfolio

A fast, accessible, responsive portfolio site for Shafiu Jimoh. Built from plain HTML, CSS and JavaScript so it can be served by GitHub Pages without a framework build step.

## Run locally

```bash
python3 -m http.server 3000 --bind 0.0.0.0
```

Open `http://localhost:3000` in a browser. The Webdev project uses the same port for Preview.

## GitHub Pages

The workflow in `.github/workflows/pages.yml` publishes the repository root on every push to `main`. In repository Settings → Pages, the source should be set to **GitHub Actions**. The site uses relative asset paths, so it works both at a repository Pages URL and on a custom domain.

Live portfolio: [https://shafiujimoh.github.io/shafiu-jimoh-social-media-portfolio/](https://shafiujimoh.github.io/shafiu-jimoh-social-media-portfolio/)

## Updating content and evidence

The verified evidence currently included in `assets/evidence/` was supplied in the Drive folder `SHAFIU SMM PORTFOLIO`. Keep the captions and date windows aligned with their screenshots. The period snapshots are deliberately not described as a controlled or causal before/after test.

The 90-day sample calendar is rendered from the calendar data in `app.js`: Weeks 1–4 adapt the documented @modella546 proposal for 30 November–27 December 2026; Weeks 5–12 are illustrative extensions. Update each source label if the underlying plan or delivery status changes.

The three cards in the video-edit section are honest placeholders because no finished editing samples were present in the source folder. Add approved files under `assets/edits/`, update `index.html` to embed them, and remove the placeholder note only when real samples are present. Keep image files in `assets/evidence/` and preserve descriptive alt text.

The self-initiated campaign concepts are optimized WebP graphics in `assets/campaigns/` and are labeled as speculative drafts, not published or client-approved work; verify product details before publishing any follow-up creative.

The CV PDF included for download is copied from the supplied Drive folder. Contact details and profile links are based on that CV.

## Source materials reviewed

- `Shafiu_Jimoh_Social_Media_Manager_CV.pdf` — supplied profile and experience details.
- `main (1).pdf` — TikTok account audit and four-week creator-growth content plan for @modella546.
- `main.pdf` — Sophyluxe Abuja four-week TikTok launch calendar and sales-path strategy.
- Three supplied TikTok analytics screenshots — reporting snapshots and Sep 22, 2026 post analysis.

## Accessibility and behavior

Semantic landmarks and headings, keyboard-usable navigation, reduced-motion support, focusable screenshot and campaign dialogs with Escape/arrow-key controls, descriptive image alternatives, and mobile-specific layouts are included.
