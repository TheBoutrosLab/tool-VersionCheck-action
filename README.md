# VersionCheck GitHub Action

[![GitHub release](https://img.shields.io/github/v/release/TheBoutrosLab/tool-VersionCheck-action)](https://github.com/TheBoutrosLab/tool-VersionCheck-action/actions/workflows/prepare-release.yaml)

Run [VersionCheck](https://github.com/TheBoutrosLab/tool-version-check) in GitHub Actions workflows to check and report the latest available versions of software tools.

The action reads the latest matching release tag from the repository where it
runs, compares that version with an upstream GitHub repository or Conda
package, and opens an issue when a newer version is available. An existing open
issue for the same package and latest version is reused.

## Usage

The workflow must grant `issues: write` permission so the action can create an
update issue. Check out the repository and all of its tags before running the
action. Disable persisted checkout credentials because VersionCheck does not
need authenticated Git access. The repository must use the default checkout
path so its root is `$GITHUB_WORKSPACE`.

```yaml
---
name: Check for new versions

on:
  schedule:
    - cron: '0 8 * * 1'
  workflow_dispatch:

permissions:
  contents: read
  issues: write

jobs:
  version-check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
        with:
          fetch-depth: 0
          fetch-tags: true
          persist-credentials: false

      - uses: TheBoutrosLab/tool-VersionCheck-action@v2
        with:
          source: github
          package: samtools/samtools
```

By default, release tags must use semantic versions prefixed with `v`, such as
`v1.2.3` or `v2.0.0-rc.1`. The `tag-pattern` input accepts a Bash regular
expression. The first capture group is used as the current version. If the
expression has no capture group, the whole match is used:

```yaml
- uses: actions/checkout@v7
  with:
    fetch-depth: 0
    fetch-tags: true
    persist-credentials: false

- uses: TheBoutrosLab/tool-VersionCheck-action@v2
  with:
    source: conda
    package: samtools
    tag-pattern: '^release-(.+)$'
    channels: bioconda
    subdirs: linux-64,noarch
    issue-labels: dependencies
```

Set `issue-repository` to open or reuse the issue in a repository other than
the repository being checked. Its value must use `owner/repository` format. The
workflow token cannot open issues in another repository, so pass tokens that
can. The token passed through `github-token` must be able to read the upstream
package repository. The token passed through `issue-token` must be able to read
and create issues in the issue repository. This example requests both from a
GitHub App:

```yaml
- id: read-token
  uses: actions/create-github-app-token@v3
  with:
    client-id: ${{ vars.VERSIONCHECK_APP_CLIENT_ID }}
    private-key: ${{ secrets.VERSIONCHECK_APP_PRIVATE_KEY }}
    owner: ${{ github.repository_owner }}
    permission-contents: read

- id: issue-token
  uses: actions/create-github-app-token@v3
  with:
    client-id: ${{ vars.VERSIONCHECK_APP_CLIENT_ID }}
    private-key: ${{ secrets.VERSIONCHECK_APP_PRIVATE_KEY }}
    owner: ${{ github.repository_owner }}
    permission-issues: write

- uses: TheBoutrosLab/tool-VersionCheck-action@v2
  with:
    source: github
    package: samtools/samtools
    issue-repository: TheBoutrosLab/dependency-updates
    github-token: ${{ steps.read-token.outputs.token }}
    issue-token: ${{ steps.issue-token.outputs.token }}
```

Only `github-token` is passed to the VersionCheck container, so the container
never receives a token that can write. If `issue-token` is not set, the issue
step uses `github-token`.

The `version-pattern` input is passed to VersionCheck when upstream release or
tag names also need custom version extraction. Set `include-prereleases` to
`true` to include prerelease versions.

The action runs the published `tool-version-check` image as a GitHub Actions
Docker step. The `docker-tag` input selects the image version with a built-in default tracking releases.

The `github-token` input is used for authenticated upstream GitHub queries and
by the host-side issue step. It defaults to the workflow's `github.token`; that
default only supports issues in the caller repository. No token is passed to
the VersionCheck container for Conda queries.

The action provides the following outputs:

- `current-tag`: latest repository tag matching `tag-pattern`
- `current-version`: version extracted from the matching tag
- `latest-version`: latest version reported by VersionCheck
- `update-available`: `true` when the upstream version is newer
- `issue-url`: URL of the new or existing update issue, otherwise empty

## Checking multiple repositories

The reusable workflow entrypoint expands a YAML tool inventory into one matrix
job per tool. Each job checks out the configured repository with its complete
tag history, runs the single-tool action above, and opens or reuses an issue in
the configured issue repository. A failure for one tool does not cancel the
other checks.

Call the workflow from a scheduled workflow in a central automation
repository:

```yaml
---
name: Check organization tool versions

on:
  schedule:
    - cron: '0 8 * * 1'
  workflow_dispatch:

permissions:
  contents: read

jobs:
  version-check:
    uses: TheBoutrosLab/tool-VersionCheck-action/.github/workflows/wf-check-tools.yml@v2
    with:
      tools-path: versioncheck-tools.yml
      client-id: ${{ vars.BL_VERSIONCHECK_APP_CLIENT_ID }}
    secrets:
      app_private_key: ${{ secrets.BL_VERSIONCHECK_APP_PRIVATE_KEY }}
```

Define the inventory in `versioncheck-tools.yml` in the caller
repository:

```yaml
---
tools:
  - repository: TheBoutrosLab/tool-samtools
    issue-repository: TheBoutrosLab/tool-samtools
    source: github
    package: samtools/samtools

  - repository: TheBoutrosLab/tool-bcftools
    issue-repository: TheBoutrosLab/dependency-updates
    source: conda
    package: bcftools
    channels:
      - bioconda
      - conda-forge
    subdirs:
      - linux-64
      - noarch
```

The workflow authenticates as a GitHub App. The caller must pass the Client ID as
the required `client-id` input and the App's private key as the required
`app_private_key` secret.

The App must be installed on the caller repository's owner with `Contents:
read` access to the caller repository and every configured `repository`, plus
`Issues: read and write` access to every `issue-repository`. Each job requests
short-lived installation tokens limited to the permissions it needs. A token
with `Contents: read` is used for checkout and upstream version queries. A
separate token with `Issues: write` is used only for duplicate-issue lookup and
issue creation, and is never passed to the VersionCheck container. No token is
passed to the container for Conda sources.

The `tools-path` input must be a relative path to a tracked, regular file within
the caller repository. Absolute paths, untracked files, and paths that resolve
outside the checkout are rejected.

The reusable workflow checks out its parser and single-tool action from the
exact commit containing the running `wf-check-tools.yml`. Calling the workflow
by a release tag, branch, or commit therefore uses a consistent implementation
for every matrix job and workflow rerun.

Each tool entry requires:

- `repository`: repository whose tags represent the current tool version
- `issue-repository`: repository where an update issue is opened or reused
- `package`: GitHub owner/repository or Conda package passed to VersionCheck

Entries may also set any single-tool option: `source`, `tag-pattern`,
`version-pattern`, `include-prereleases`, `channels`, `subdirs`, `docker-tag`,
and `issue-labels`. List-valued options accept either a YAML list or the same
comma- or newline-separated string accepted by the single-tool action. Unknown
keys and invalid values fail during configuration before tool repositories are
checked. A top-level YAML list is also accepted in place of the `tools` key.

## Versioning

Per [GitHub's advice](https://docs.github.com/en/actions/creating-actions/about-custom-actions#using-tags-for-release-management), this repository uses semantic version tags. Full semantic version tags are immutable, while major version tags are updated to the latest compatible release.

Callers should use the latest major version tag for stable, backwards-compatible updates.

## License

Author: Yash Patel

tool-VersionCheck-action is licensed under the GNU General Public License version 2. See the file LICENSE for the terms of the GNU GPL license.

tool-VersionCheck-action provides a GitHub Actions interface for VersionCheck.

Copyright (C) 2026 Sanford Burnham Prebys Medical Discovery Institute ("Boutros Lab")

This program is free software; you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation; either version 2 of the License, or (at your option) any later version.

This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU General Public License for more details.
