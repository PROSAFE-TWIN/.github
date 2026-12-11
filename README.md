<!--
Copyright 2026 Fraunhofer-Gesellschaft zur Förderung der angewandten Forschung e. V.

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.

SPDX-FileCopyrightText: Fraunhofer-Gesellschaft zur Förderung der angewandten Forschung e.V.
SPDX-License-Identifier: Apache-2.0
-->

<!-- This file was developed with AI assistance. -->

# PROSAFE-TWIN GitHub organization

Shared community guidelines and reusable GitHub Actions workflows for the PROSAFE-TWIN organization.

## Community resources

- [Contributing guidelines](CONTRIBUTING.md): how to report issues and propose changes.
- [Code of conduct](CODE_OF_CONDUCT.md): expectations for participation.
- [Security policy](SECURITY.md): how to report suspected vulnerabilities privately.
- [Issue templates](.github/ISSUE_TEMPLATE/) and the [pull request template](.github/PULL_REQUEST_TEMPLATE.md): structured descriptions for contributions.

These files are organization defaults for eligible repositories that do not provide their own corresponding files. The [private vulnerability reporting form](.github/VULNERABILITY_REPORT.yml) is also shared; its availability depends on private vulnerability reporting being enabled in the affected repository.

## Agent guidelines

[AGENTS.md](AGENTS.md) describes shared conventions for AI-assisted contributions. It is not automatically inherited by other repositories. The [repository template](https://github.com/PROSAFE-TWIN/TEMPLATE) includes local agent instructions directing agents to fetch these central guidelines, with space for repository-specific additions. Fetching depends on the agent's capabilities and network access.

## Shared workflows

The [organization checks workflow](.github/workflows/organization-checks.yml) is the shared entry point for shared, organization-wide repository checks, for example license and copyright checks.

Every repository needs a workflow to call these shared organization checks - shared workflows are not inherited automatically. Callers reference `main` and receive updates to the shared checks without local workflow changes. Their events, token permissions, and available secrets constrain which checks can run.

Each repository supplies its own copyright and license metadata and license texts. Contributors can check compliance locally with the [REUSE tool](https://reuse.software/):

```sh
reuse lint
```
