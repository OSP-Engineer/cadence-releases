# Deployment record

Target: public `OSP-Engineer/cadence-releases` GitHub repository, GitHub Pages,
and GitHub Releases. Budget: USD 0.

Public URL: `https://osp-engineer.github.io/cadence-releases/`

Release asset URL:
`https://github.com/OSP-Engineer/cadence-releases/releases/download/v0.2.0-beta.1/Cadence-0.2.0-beta.1-win-x64.zip`

The source repository remains private. Only `release-channel/` content and the
deterministic binary/package receipts are eligible for the public repository.
There are no environment variables or secrets.

Rollback: each site deployment is a Git commit and each binary is a versioned
GitHub prerelease asset. Revert the public commit to roll the site back; restore
the prior recommended release without replacing an asset under an existing tag.

## Deployed release evidence

- Verified at: `2026-08-10T04:50:49Z`
- Private source merge: `fdd7041da700612342071a2733247c93645c44dc`
- Public release-channel commit: `85fe468576f9b000ca15768ef8976747ac19a873`
- Successful Pages run: `31356664033`
- Prerelease: `https://github.com/OSP-Engineer/cadence-releases/releases/tag/v0.2.0-beta.1`
- ZIP size: `72,579,109` bytes
- ZIP SHA-256: `2bb18c803312eda4068e09a8916ea3e56b1613862004cd43629e9b2656ff54fe`
- HTTPS: enforced by the GitHub Pages binding; production sends HSTS
- Public asset proof: unauthenticated HEAD returned HTTP 200, the exact byte
  count, and `application/octet-stream`; the public manifest and checksum file
  contain the same digest

GitHub Pages does not expose custom response-header configuration for this
project. Production sends HSTS and a ten-minute cache policy; CSP, referrer
policy, and frame restrictions are therefore supplied in page markup where
supported. No claim is made that they are response headers.

## Exact rollback

1. Keep the versioned `v0.2.0-beta.1` assets immutable. Never replace a binary
   under an existing tag.
2. For a site regression, restore the known-good release tree from
   `85fe468576f9b000ca15768ef8976747ac19a873` in a clean public-repository
   checkout with `git restore --source 85fe468576f9b000ca15768ef8976747ac19a873 -- .`,
   review the diff, commit it as a rollback, push `main`, and wait for the Pages
   run to succeed. This preserves history and avoids rewriting the branch.
3. For a binary regression, mark the prerelease non-recommended or draft it,
   restore the previously verified tag as the recommended download, and post
   the exact affected digest. Do not delete the receipt.
4. Confirm `/`, `/support.html`, `/privacy.html`, the branded 404, and the
   selected asset from an unauthenticated client after rollback.
