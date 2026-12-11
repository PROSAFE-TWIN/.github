<!--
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
- Run the applicable checks and report any that could not be run.

## Licensing and AI disclosure

- Follow the repository's license and REUSE metadata requirements. Preserve existing copyright and third-party license notices.
- If an AI assistant makes a non-trivial change to a file (anything beyond pure formatting, renames, or comment-only edits), add `This file was developed with AI assistance.` as a comment directly below its license header. If license metadata is maintained separately and the file has no header, put the comment near the top, after any required shebang or front matter.
- For files that cannot contain comments, add the marker below the applicable SPDX metadata in a neighboring `.license` file, creating it with the correct copyright and license metadata if necessary. Do not duplicate an existing marker.

## Style

- Document functions and classes according to the language and repository conventions, including their purpose and any non-obvious behavior.
- Keep naming, formatting, and commenting consistent with the surrounding code.
- Write clear, maintainable code and use comments to explain intent or non-obvious decisions.

## Security

- Do not expose credentials, personal data, or other sensitive information. Follow the receiving repository's security policy for suspected vulnerabilities.
