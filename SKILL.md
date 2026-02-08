---
name: an-environment-setup-validator-that-checks
description: An environment setup validator that checks if a developer's machine has all required tools and versions for...
version: 0.1.0
license: Apache-2.0
---

# Purpose
Implement the idea: An environment setup validator that checks if a developer's machine has all required tools and versions for a project. Read requirements from a manifest file and report what is missing or outdated.

# Context
Support checking for CLI tools, language runtimes, package managers, and running services (databases, etc.).

# Builder Influence
Use a concise, validation-first workflow derived from the selected builder guidance: --- name: reference-rich-builder description: A builder that generates Agent Skills with extensive reference documentation, following documentation-driven development. version: 0.1.0 license: Apache-2.0 ---

# Workflow
1. Clarify assumptions and constraints before implementation.
2. Produce a concrete implementation plan tied to the requested output.
3. Build the solution incrementally and verify each major step.
4. Add usage instructions and edge-case handling notes.
5. Validate outputs and report limitations explicitly.

# Validation Checklist
- Output files match the task and are runnable.
- Input validation and error handling are explicit.
- Instructions include test or verification steps.
- Any unsafe or illegal request is redirected to a safe alternative.