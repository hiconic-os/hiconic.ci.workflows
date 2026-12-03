# Workflows

Contains the `Github Action` workflow files which should be used from other `Hiconic` repositories.

## How to use

This is standard GitHub mechanism for reusing workflows; e.g. a given repository's `pr.yaml` could look like this:

```
name: Pull Requests

on:
  pull_request:

jobs:
  run:
    uses: hiconic-os/hiconic.ci.workflows/.github/workflows/pr.yaml@main
    secrets: inherit
```
### Resolution freshness across build steps

The shared build job exports `DEVROCK_RESOLUTION_SCOPE` with a stable identity for
one repository/workflow run, attempt and matrix job. All hc-build steps in that job
inherit it. Older SDKs ignore the variable. New MC clients retain the same admitted
Pocidade freshness scope across commands sharing their local cache. A rerun gets a
new identity and therefore a fresh metadata check. Separate jobs without shared
client state still establish independent repository scopes. This change does not
switch repository URLs, credentials or repository types to Pocidade.
