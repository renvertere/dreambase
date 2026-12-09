---
title: DreamBase Quick Start
type: guide
tags:
  - dreambase
  - quick-start
  - obsidian
updated: 2026-12-08
---

# DreamBase Quick Start

## Requirements

- Obsidian
- Templater community plugin
- Dataview community plugin
- An LLM capable of following Markdown instructions, if using prompt-backed generation

DreamBase does not require application code or repository scripts. The optional `makeobsvault` shell helper remains available in `resources/documents/VAULT_SETUP.md` for users who already rely on it.

## Choose a Resource

- Use **Neutron** for an intuitive, non-technical explanation.
- Use **Atom** for one precise technical concept.
- Use **How-To** for a repeatable procedure.
- Use **Troubleshooting** for diagnosis and resolution.
- Use **Course Readme** for a learning path.
- Use **Meeting Transcript** or **Video to Atom** for source extraction.
- Use **Standard Operating Procedure** for controlled operations.
- Use **Text to Image**, **Life and Philosophy**, or **Web Report** for their specialized formats.
- Use the Dashboard, Exercise, Journal, and Assessment templates directly in Obsidian.

## Prompt-Backed Workflow

1. Open `resources/tlcr/TLCR.md`.
2. Select and copy the complete TLCR entry for your resource.
3. Paste it into your LLM and wait for acknowledgement.
4. Provide your subject or source material.
5. Save the returned complete Markdown document in the appropriate vault location.

## Required Output

The response must deliver the note as literal source inside exactly one four-backtick outer `markdown` fence. Inside that fence, the note must begin with YAML document properties and include the entire selected template. Only an actual supporting-asset download link may appear after the closing fence.

## Project Scope

For topic-isolated vaults, provide the LLM with `content/prompts/llm_project_instructions.md` and complete its project-initialization sequence before generating notes.
