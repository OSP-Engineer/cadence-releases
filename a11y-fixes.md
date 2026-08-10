# Accessibility gate

Initial source review found no blocker. Implemented safeguards:

1. One `h1`, ordered headings, and header/nav/main/footer landmarks per page.
2. Skip-to-main link and visible 3:1+ focus ring.
3. Real anchors for every action; no click handlers or JavaScript.
4. Captions/scope on tables and text labels for every status.
5. Body/secondary/focus contrast recorded in `design-system.md`.
6. Screenshot has descriptive alt text and fixed dimensions.
7. Reduced-motion override and no autoplay/flashing content.

Automated axe and Lighthouse results are recorded in `verify-report.md` after
the local and deployed crawl.
