# AI Coding Assistants

This document provides guidance for AI tools and developers using AI
assistance when contributing to CardinalIceBoats.

**CardinalIceBoats follows the same guidelines as the Linux kernel project for
AI-assisted contributions.** See the upstream policy here:
<https://docs.kernel.org/process/coding-assistants.html>

The rules below mirror that policy, adapted to CardinalIceBoats's license and
project layout. If anything is unclear, the kernel document is the
authoritative reference for intent.

AI tools helping with CardinalIceBoats development should follow the standard
project development process:

- [CONTRIBUTING.md](../CONTRIBUTING.md) — development workflow, commit
  conventions, and PR guidelines
- [AI-CONTRIBUTIONS.md](../AI-CONTRIBUTIONS.md) — special rules for AI 
  agents.


## Licensing and Legal Requirements

All contributions must comply with CardinalIceBoats's licensing requirements:

- CardinalIceBoats is dedicated to the public domain under **CC0 1.0** — see the
  [LICENSE](../LICENSE) file
- New source files should use the SPDX license identifier `CC0-1.0` where
  applicable to the file type
- Contributions must be compatible with CC0 1.0. By contributing, you waive your
  copyright and related rights in the contribution.

## Signed-off-by and Developer Certificate of Origin

**AI agents MUST NOT add `Signed-off-by` tags.** Only humans can legally
certify the Developer Certificate of Origin (DCO). The human submitter
is responsible for:

- Reviewing all AI-generated code
- Ensuring compliance with licensing requirements
- Adding their own `Signed-off-by` tag (when the project requires DCO)
  to certify the contribution
- Taking full responsibility for the contribution

AI agents MUST NOT add `Co-Authored-By` trailers for themselves either.
A human reviewer owns the contribution; the AI's involvement is recorded
via `Assisted-by` (see below).

## Attribution

When AI tools contribute to CardinalIceBoats development, proper attribution helps
track the evolving role of AI in the development process. Contributions
should include an `Assisted-by` tag in the commit message trailer in the
following format:

```
Assisted-by: AGENT_NAME:MODEL_VERSION
```

Where:

- `AGENT_NAME` — name of the AI tool or framework (e.g., `Claude`,
  `Copilot`, `Cursor`)
- `MODEL_VERSION` — specific model version used (e.g.,
  `claude-opus-4-7`, `gpt-5`)

Do **not** put development tools (git, Gradle, the JDK, the Kotlin
compiler, editors) in the trailer.

### Example

```
Fix mouse button IDs on Minecraft 26.3

Minecraft 26.3 uses SDL, not GLFW. SDL starts mouse button numbers
at 1. GLFW started them at 0. SDL also has a different order for the
right and middle buttons. Because of this, the libIPN key codes for
mouse buttons changed. Saved hotkeys for mouse buttons did not work.

KeyCodes.mouseButtonToKeyCode now maps the SDL buttons to the old
MOUSE_BUTTON_1 to MOUSE_BUTTON_8 codes. Config files from older
versions continue to work.

Assisted-by: Claude:claude-opus-5-5
Signed-off-by: Jane Developer <jane@example.com>
```

## Scope and Responsibility

Using an AI assistant does not reduce the contributor's responsibility.
The human submitter must:

- Understand every line that lands in the PR
- Verify that generated code compiles, operates correctly in manual tests
  in a Minecraft client, and follows the project style
- Confirm that any referenced APIs, flags, or file paths actually exist
  in the current tree (AI models may hallucinate identifiers)
- Not submit AI output verbatim without review

Reviewers may ask for clarification on any change regardless of how it
was produced. "An AI wrote it" is not an acceptable answer to a design
question.
