# Verify report - Cadence release channel - 2026-08-10

## Verdict: PASS; public unsigned founder prerelease live

Source product commit: `bc79dbcf44ef1d924223312a6914240ce430c663`

Artifact: `Cadence-0.2.0-beta.1-win-x64.zip`

SHA-256: `2bb18c803312eda4068e09a8916ea3e56b1613862004cd43629e9b2656ff54fe`

| Gate | Result | Evidence |
|---|---|---|
| Source preservation | PASS | Clean start on `agent/cadence-founder-release`; private origin retained |
| Release build | PASS | .NET 9 Release x64, zero errors and zero warnings |
| Tests | PASS | 4/4 headless xUnit tests |
| Dependency audit | PASS | zero vulnerable packages after patched SQLite bundle pin |
| App accessibility tripwire | PASS | every code-built interactive control has a nearby accessible name |
| Live database health | PASS | new and extracted binaries returned exit 0/integrity true while existing tray app remained open |
| Deterministic package | PASS | two builds from the same commit produced identical SHA-256 and 72,579,109 bytes |
| Exact extraction | PASS | 501 source/package files, zero mismatches, zero private/development files |
| Signature truth | PASS | `NotSigned`, disclosed on every download/support boundary |
| HTML validation | PASS | 7/7 HTML files valid under project rules |
| Internal links | PASS | 9 crawled routes/assets, all HTTP 200 |
| Mobile layout | PASS | 390x844; no document overflow; code/table overflow contained locally |
| Lighthouse | PASS | six P0 pages: 100 performance/accessibility/best-practices/SEO; LCP 0.8-0.9s, CLS 0, TBT 0ms |
| Console | PASS | zero final page console errors after favicon/CSP fixes |
| Secrets/private data | PASS | no credential signatures; package omits database, preferences, logs, and PDBs |
| Public deploy | PASS | Public repo commit `85fe468`; Pages run `31356664033` succeeded; HTTPS/HSTS live |
| Public routes | PASS | 12 required routes/assets returned 200; branded missing route returned 404 |
| Public artifact | PASS | Unauthenticated HEAD returned 200, 72,579,109 bytes; public checksum and manifest match the local digest |
| Production mobile | PASS | 390px browser check: no document overflow; exact digest and asset URL rendered |
| Production Lighthouse | PASS | 100 performance/accessibility/best-practices/SEO; LCP 1.2s, CLS 0, TBT 2ms, zero console errors |
| Response headers | DISCLOSED | GitHub Pages supplies HSTS/cache; CSP/referrer/frame controls are page markup, not claimed as response headers |

## Deliberate limitations

- The existing Cadence tray process was not stopped. The legacy 173-assertion
  self-test writes synthetic rows into the live database and therefore was not
  run in this pass. Its last documented state remains historical evidence, not
  a new claim. Run it on a clean Windows profile before promoting beyond beta.
- The app UI code did not change except for one nullable annotation. Existing
  screenshots and the source a11y tripwire were reviewed; a new clean-profile
  Narrator/NVDA walk remains a promotion gate.
- The founder beta is x64 and unsigned, with no automatic updater.
- Payment is closed. The public page presents a proposed USD 49 founding
  license and founder-request intake only; it does not claim users, payments,
  or revenue.
