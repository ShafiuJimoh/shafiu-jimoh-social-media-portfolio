# Portfolio redesign plan

## Direction

Three low-probability visual directions considered: (0.08) post-punk culture-magazine editorial, (0.06) broadcast control-room interface, and (0.09) neo-brutalist print studio. Choose the post-punk editorial direction: a sharp, energetic content strategist's field journal, not a generic SaaS template or a simulated editing dashboard.

- **Design movement:** Contemporary editorial print design with post-punk poster energy.
- **Core principles:** Evidence before decoration; emphatic type; saturated flat color blocks instead of gradients; motion only when it communicates navigation or sequence.
- **Color philosophy:** Warm chalk and near-black create a grounded professional canvas. Flame vermilion is the ownable attention color; hard cobalt provides an intentional contrast for data and selected controls. No blue-purple gradient, glass cards, or diffuse glow effects.
- **Palette:** Ink `#1D1B1A`; chalk `#F3EBDD`; paper `#E7DDCD`; vermilion `#F04F2F`; cobalt `#2447B8`; muted ink `#68615B`.
- **Layout paradigm:** Asymmetric magazine spreads, open whitespace, oversized figures and labels, framed evidence only where an image needs containment. A compact chapter rail doubles as scroll progress.
- **Signature elements:** A vermilion chapter marker and rule; numbered mono micro-labels; an animated but restrained three-step Hook → Hold → Share panel.
- **Interaction philosophy:** Existing calendar tabs and evidence lightbox remain intact. Add a scroll-aware section navigator, keyboard-friendly creative-loop tabs, and one-click script copying with clear status feedback.
- **Animation:** Short line/position transitions tied to scroll or selection; no constant decorative loops. All motion yields to `prefers-reduced-motion`.
- **Typography:** Barlow Condensed for display headlines and large metrics; Instrument Sans for body/UI; IBM Plex Mono for compact labels and metadata. Maintain readable mobile sizes and line lengths.
- **Brand essence:** Social strategy that turns real audience signals into repeatable creative decisions; sharp, lively, evidence-led.
- **Brand voice:** Direct, specific, practical. Examples: “Earn the next second.” “Make the signal useful.”
- **Wordmark & logo:** Keep the established S/ monogram, recolor its slash as the vermilion signature, and use it as a simple print-like stamp rather than adding a stock symbol.
- **Signature brand color:** Flame vermilion `#F04F2F`.

## Implementation and structure

Continue the current one-page, static HTML/CSS/JavaScript architecture and the existing Webdev-managed preview. Preserve all supplied evidence, analytics caveats, scripts, calendar, CV and relative asset paths for GitHub Pages under a repository subpath. `index.html` owns semantic sections and interactive controls; `styles.css` supplies the existing component baseline and `brand.css` owns the new theme, responsive editorial layouts, focus states and reduced-motion behavior; `app.js` owns the existing calendar/lightbox plus scroll progress, active chapters, creative-loop tabs and script-copy feedback. Keep original assets under `assets/` and the monogram under `icons/`.

## Material constraints

No real editing video was supplied, so do not add simulated sample footage. New movement should be lightweight and accessible; do not remove existing content or make critical evidence rely on animation. Deliver by committing to the Webdev-managed `origin/main` and pushing the same commit to the separate `github` remote, then wait for the GitHub Pages workflow and test the public URL and core assets.
## Campaign concept gallery extension (2026-12-01)
Add a dedicated section of three original, speculative social campaign draft visuals for the audience/content lanes already documented in the portfolio. Use the existing warm-chalk/ink/vermilion/cobalt identity as the connective thread, but give each campaign its own art direction and tactile print/editorial language. Draft assets must be individually generated for this project, contain no copied layout or known brand marks, and avoid fabricated performance claims or client approvals. Make their status explicit as self-initiated concept drafts. Store final image files in `assets/campaigns/`, add a responsive campaign gallery and accessible large-view interaction in `index.html`/`brand.css`/`app.js`, and preserve all prior portfolio material. Re-check all assets, existing interactions and deployment. Push the same finished change to the Webdev `origin/main` and separate `github/main`, then verify GitHub Pages and live asset responses.
