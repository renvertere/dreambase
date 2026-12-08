---
title: DreamBase
type: project-readme
tags:
  - obsidian
  - templates
  - knowledge-base
updated: 2026-12-08
---

# 🌌 DreamBase

DreamBase is a collection of Obsidian templates and LLM prompts for consistent knowledge capture. It is maintained by **DreamScape3^ VL (Virtual Learning)**.

## Requirements

- [Obsidian](https://obsidian.md/)
- [Templater](https://obsidian.md/plugins?id=templater-obsidian)
- [Dataview](https://obsidian.md/plugins?id=dataview)

DreamBase contains no application runtime or standalone repository scripts.

## Quick Start

1. Clone or download DreamBase.
2. Follow the [vault setup guide](resources/documents/VAULT_SETUP.md), or copy the templates and prompts into an existing vault.
3. Choose a combined prompt and template from the [TLCR catalogue](resources/tlcr/TLCR.md).
4. Paste it into an LLM, wait for acknowledgement, then provide your subject or source material.
5. Save the returned Markdown document in your vault.

Use **Neutron** for intuitive understanding and **Atom** for technical depth.

## Repository Guide

- [Templates](content/templates/README.md) — Obsidian document structures and properties.
- [Prompts](content/prompts/README.md) — instructions that guide LLM output.
- [Resources](resources/README.md) — documentation, TLCR entries, indexes, images, and the registry.
- [Samples](samples/README.md) — every active template populated for Rocket Science and Drawing in Crayon.
- `.obsidian/` — the Obsidian configuration and required plugins.
- `content/knowledgebase/` — destination structure for generated vault notes.

## Output Standard

Every prompt-backed response must be one complete Obsidian-compatible Markdown document. It must begin with exactly one YAML properties block, preserve every template property and section, resolve Templater expressions, and contain no surrounding commentary or outer code fence.

## Documentation

- [Quick-start guide](resources/documents/TLDR.md)
- [Template and prompt reference](resources/documents/TEMPLATE_AND_PROMPTS.md)
- [LLM instructions](resources/documents/LLM_INSTRUCTIONS.md)
- [Contributing guide](CONTRIBUTING.md)

## License

DreamBase is available under the [MIT License](LICENSE.md).
