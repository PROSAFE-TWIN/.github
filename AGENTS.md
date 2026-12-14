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

# Agent guidelines

## Before making changes

- Read the receiving repository's contribution guidelines and follow its existing conventions before making changes.
- Keep changes focused, preserve unrelated work, and avoid introducing unnecessary dependencies.
- When drafting an issue or pull request, use the receiving repository's applicable template, including organization defaults where applicable.

## Documentation and verification

- Update relevant documentation and tests when changing behavior.
- Where applicable, document installation, configuration, APIs, architecture, troubleshooting, and reproducible examples or tutorials.
- Document model assumptions, limitations, and uncertainty; for datasets, document provenance, access, licensing, and reuse conditions.
- Use synthetic or authorized data in public examples; do not expose sensitive data or publish material without permission.
- Run the applicable checks and report any that could not be run.

## Licensing and AI disclosure

- Add accurate SPDX copyright and license metadata for every file. Use `SPDX-FileCopyrightText` for the year(s) and actual copyright holder or author, and `SPDX-License-Identifier` for the applicable license. Use the repository's `LICENSE` when it applies, but do not overwrite existing file-specific metadata or a third-party license with the repository's default; preserve existing copyright notices and attribution.
- Put the text for every used license in the repository's `LICENSES/` directory, named with its SPDX identifier, and reference the applicable license from each file with `SPDX-License-Identifier`. For files that cannot contain comments, use a neighboring `.license` file with the SPDX metadata. Follow REUSE conventions and run `reuse lint` if available.
- If an AI assistant makes a non-trivial change to a file (anything beyond pure formatting, renames, or comment-only edits), add `This file was developed with AI assistance.` as a comment directly below its license header. If license metadata is maintained separately and the file has no header, put the comment near the top, after any required shebang or front matter.
- For files that cannot contain comments, add the marker below the applicable SPDX metadata in a neighboring `.license` file, creating it with the correct copyright and license metadata if necessary. Do not duplicate an existing marker.

## Style

- Use [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) for commit messages and pull request titles.
- Document functions and classes according to the language and repository conventions, including their purpose and any non-obvious behavior.
- Keep naming, formatting, and commenting consistent with the surrounding code.
- Write clear, maintainable code and use comments to explain intent or non-obvious decisions.

## Security

- Do not expose credentials, personal data, or other sensitive information. Follow the receiving repository's security policy for suspected vulnerabilities.
