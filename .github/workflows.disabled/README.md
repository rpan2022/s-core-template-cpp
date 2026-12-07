# *******************************************************************************
# Copyright (c) 2026 Contributors to the Eclipse Foundation
#
# See the NOTICE file(s) distributed with this work for additional
# information regarding copyright ownership.
#
# This program and the accompanying materials are made available under the
# terms of the Apache License Version 2.0 which is available at
# https://www.apache.org/licenses/LICENSE-2.0
#
# SPDX-License-Identifier: Apache-2.0
# *******************************************************************************

# Disabled GitHub workflows

These pipeline definitions are **inactive**. GitHub Actions only runs YAML files
that live directly in `.github/workflows/`, so nothing in this directory executes
on push, pull request, schedule or manual dispatch.

They were moved here because this repository is being reduced to a small
C++-only module skeleton and the CI will be rewritten from scratch. The files are
kept for reference only:

| File               | What it did                                                                 |
| ------------------ | --------------------------------------------------------------------------- |
| `on-pr.yml`        | `pre-commit` plus `bazel test //...` on pull requests                       |
| `docs.yml`         | Documentation CI via `eclipse-score/cicd-workflows/.github/workflows/docs.yml` |
| `docs-publish.yml` | Publishes the built documentation via the upstream reusable workflow        |
| `on-daily.yml`     | Nightly build/test via `eclipse-score/cicd-workflows/.github/workflows/daily.yml` |
| `sync-template.yml`| Monthly sync from `eclipse-score/module_template` (needs `SCORE_APPROVALS_PAT`) |

To re-enable one, move it back into `.github/workflows/`:

```bash
git mv .github/workflows.disabled/on-pr.yml .github/workflows/on-pr.yml
```

Related files that are still in the repository and were only used by these
pipelines: `.github/actions/gitlint/action.yml` (composite action used by
`on-pr.yml`) and `.github/templatesyncignore.txt` (ignore list used by
`sync-template.yml`).
