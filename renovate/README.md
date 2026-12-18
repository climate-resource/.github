# Renovate

`base.json` is the shared Renovate preset.
A repository extends it with `"extends": ["local>climate-resource/.github//renovate/base"]`.
Every non-major update lands in one weekly pull request that merges once its checks pass,
and each major gets its own pull request.

The preset reads `@climate-resource` packages from GitHub Packages with the `GH_PACKAGES_TOKEN` Mend secret.
It is an organisation credential in the Mend developer portal,
holding a classic personal access token with `read:packages`.
Without it, every lock file update in a repository that uses those packages fails with a 401.

Repositories that do not use GitHub Packages can extend
`local>climate-resource/.github//renovate/common` directly.
It contains the same update rules without the npm host rule.
Self-hosted Renovate validates secret references before looking for dependencies,
so even Python-only repositories would otherwise need the Mend secret.
