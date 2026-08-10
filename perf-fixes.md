# Performance audit and fixes

## Resolved

1. Added a root favicon to remove the browser's automatic 404 and console error.
2. Removed `frame-ancestors` from meta CSP because browsers ignore that
   directive outside an HTTP header. GitHub Pages controls the production
   header boundary.
3. Added explicit overflow containment for commands, hashes, and proof tables
   so the 390-pixel document has no horizontal overflow.
4. Kept the page at zero JavaScript and one 98,808-byte product screenshot.

## Re-measurement

Mobile Lighthouse on `/`, privacy, terms, support, health, and known issues:
performance 100, accessibility 100, best practices 100, SEO 100. LCP was
0.8-0.9 seconds, CLS 0, and TBT 0 milliseconds on the local release output.

The Windows Lighthouse launcher emitted a temp-directory cleanup warning after
writing each complete JSON report; each report was parsed and contained the
scores above. The warning concerns audit-tool cleanup, not the site.
