# Etch releases

Public release files for the **Etch** desktop app: signed installers and the updater feed.

The source code lives in the private `informal-network/etch-app` repository on
GitLab. This repository holds release assets only; nothing here is built from this
repo, and no source archive is ever mirrored.

Changes to this repository are made on GitLab
(https://gitlab.com/informal-network/etch-releases) and mirrored to GitHub. The
releases themselves are published on GitHub, because installed apps check
github.com/informal-network/etch-releases for updates.

- Update feed: `releases/latest/download/update.json`
- Every asset is listed in `SHA256SUMS`; each updater payload ships with its
  `.sig` minisign signature.

## Release policy

Releases follow the [continuous canary policy](docs/RELEASE-POLICY.md): etch-app
mirrors each release here as soon as it is cut, and nothing waits for a time
gate. The update channel rolls each release out in stages.
