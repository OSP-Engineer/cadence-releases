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

The final commit, artifact digest, release URL, Pages build, unauthenticated
download, headers, and verification timestamp are recorded after deployment.
