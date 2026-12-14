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

# Contributing

Thank you for contributing to PROSAFE-TWIN. These guidelines apply unless a repository provides its own contributing instructions.

## Before you start

- Read the repository's README, documentation, license, and any contribution guidelines specific to that repository.
- Follow the repository's code of conduct, or the [default code of conduct](https://github.com/PROSAFE-TWIN/.github/blob/main/CODE_OF_CONDUCT.md) if it has none.
- Search existing issues and pull requests before opening a new one. For a significant change, open an issue first to discuss the approach.
- Do not include personal data, credentials, or other sensitive information in issues, pull requests, logs, or examples.

## Reporting issues

Choose the relevant issue template and provide enough context for maintainers to understand the problem or request. Do not open public issues for suspected vulnerabilities. Use the affected repository's private vulnerability reporting form and follow its security policy or our [default security policy](https://github.com/PROSAFE-TWIN/.github/blob/main/SECURITY.md).

## Submitting changes

1. Fork the repository or create a branch, as appropriate for your access.
2. Make a focused change and follow the repository's coding, documentation, licensing, and copyright conventions.
3. Add or update tests and documentation where appropriate. Run the relevant checks described by the repository and record anything you could not run.
4. Open a pull request against the appropriate branch. Describe the change, link related issues, and explain how you tested it.
5. Respond to review feedback and keep the pull request up to date.

Only submit material you have the right to contribute. Contributions are subject to the receiving repository's license and any applicable contribution terms.

## Documentation and reproducibility

Document contributions so others can install, use, reproduce, and extend them. As applicable to the repository and change, provide:

- Installation requirements, configuration, and troubleshooting guidance.
- API documentation, architecture and integration details, and examples or step-by-step tutorials.
- Reproducible instructions for running examples, notebooks, tests, and reference deployments, including dependencies and input requirements.
- For models and analysis, the intended use, assumptions, limitations, and interpretation of uncertainty.
- For datasets, metadata describing provenance, structure, access, licensing, and reuse conditions; document restrictions and anonymization procedures where applicable.

Keep documentation and examples current with the implementation. Use synthetic or authorized data in public examples, and do not publish sensitive data or material without the necessary permissions.

## Commit messages and pull request titles

Use [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) for commit messages and pull request titles:

```text
feat: add sensor validation
fix(parser): handle missing timestamps
docs: clarify installation instructions
```

## License and copyright

Every file must have accurate copyright and license metadata in SPDX format. Add SPDX metadata to new files and update it when making changes that require updating copyright information. Use `SPDX-FileCopyrightText` for the copyright holder or author, and `SPDX-License-Identifier` for the applicable license. Follow the receiving repository's `LICENSE` when it applies, but do not replace existing file-specific metadata or a third-party license with the repository's default license. Preserve existing copyright notices and attribution.

Every license used in the repository must have its license text in the `LICENSES/` directory, named with its SPDX identifier (for example, `LICENSES/Apache-2.0.txt`). Reference the applicable license from each file using `SPDX-License-Identifier`. For formats that cannot contain comments, put the SPDX metadata in a neighboring `.license` file (for example, `diagram.png.license`). Place headers after any required shebang or front matter. For example, a Fraunhofer-owned file licensed under Apache-2.0 may use:

```python
# SPDX-FileCopyrightText: Fraunhofer-Gesellschaft zur Förderung der angewandten Forschung e.V.
# SPDX-License-Identifier: Apache-2.0
```

Follow the [REUSE tutorial](https://reuse.software/tutorial/) and run `reuse lint` if available.

## AI-assisted contributions

If an AI assistant makes a non-trivial change to a file (anything beyond pure formatting, renames, or comment-only edits), add the following comment directly below its license header, using the file format's comment syntax. If license metadata is maintained separately and the file has no header, place the comment near the top, after any required shebang or front matter:

```python
# This file was developed with AI assistance.
```

For files that cannot contain comments, add the same text below the applicable SPDX metadata in a neighboring `.license` file, creating it with the correct copyright and license metadata if necessary. Do not duplicate an existing marker.

Contributors are responsible for reviewing and testing their contributions.