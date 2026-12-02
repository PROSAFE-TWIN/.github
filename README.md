<!--
SPDX-FileCopyrightText: Fraunhofer-Gesellschaft zur Förderung der angewandten Forschung e.V.
SPDX-License-Identifier: Apache-2.0
-->

<!-- This file was developed with AI assistance. -->

# PROSAFE-TWIN GitHub organization

This repository contains shared resources and configuration for the PROSAFE-TWIN GitHub organization.

## Shared community files

The [contributing guidelines](CONTRIBUTING.md), [code of conduct](CODE_OF_CONDUCT.md), [security policy](SECURITY.md), [private vulnerability reporting form](.github/VULNERABILITY_REPORT.yml), [issue templates](.github/ISSUE_TEMPLATE/), and [pull request templates](.github/PULL_REQUEST_TEMPLATE/) are organization defaults. GitHub uses these files for eligible repositories that do not provide their own corresponding files. Choose `bug_fix.md`, `feature.md`, or `maintenance.md` by adding the filename with the `template` query parameter to the PR creation URL; no template is selected automatically. This repository must be public and the defaults must be on its default branch to take effect; repository-specific files take precedence.

Private vulnerability reporting must also be enabled for each repository or through an organization security configuration; the form alone does not enable it. See [GitHub's setup instructions](https://docs.github.com/en/code-security/how-tos/report-and-fix-vulnerabilities/configure-vulnerability-reporting/configure-for-a-repository).

## Agent guidelines

[AGENTS.md](AGENTS.md) provides shared guidance, but GitHub does not automatically distribute it to other repositories. To apply it organization-wide to supported Copilot features, an organization owner can copy its instructions into **Settings > Copilot > Custom instructions**. These settings require Copilot Business or Enterprise and do not apply to local client sessions. See [GitHub's instructions](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/add-custom-instructions/add-organization-instructions).

## Shared workflows and actions

### REUSE license and copyright compliance workflow

The [REUSE workflow](.github/workflows/reuse-license-and-copyright-compliance.yml) checks the calling repository for license and copyright metadata. Each repository must provide its own REUSE metadata and license texts. See the [REUSE tutorial](https://reuse.software/tutorial/).

To run it on pull requests, add the following workflow to the repository after the shared workflow is available on `main`:

```yaml
name: REUSE License and Copyright Compliance

on:
  pull_request:

permissions:
  contents: read

jobs:
  reuse:
    uses: PROSAFE-TWIN/.github/.github/workflows/reuse-license-and-copyright-compliance.yml@main
```

For a required status check, select the check reported by this workflow after its first run. Alternatively, if supported by your GitHub plan, require the shared workflow in an organization ruleset. Test existing repositories for REUSE compliance before enforcing the check.
