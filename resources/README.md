---
title: DreamBase Resources
type: folder-readme
tags:
  - resources
  - documentation
  - reference
updated: 2026-12-08
---

# DreamBase Resources

This folder contains the supporting documentation, indexes, combined prompt/template entries, images, and canonical resource registry for DreamBase.

## Contents

| Path | Purpose |
| --- | --- |
| `registry.yaml` | Maps each active resource to its canonical Template, Prompt, and TLCR paths and records verification status. |
| `documents/` | User guides, LLM instructions, the template reference, and vault setup documentation. |
| `tlcr/` | Copy-ready Prompt + Template combinations and their catalogue index. |
| `template_overview/` | Human-readable template index and historical template breakdowns. |
| `img/` | Images used by DreamBase documentation. |

## Source of Truth

- Template structure: `content/templates/`
- Prompt behavior: `content/prompts/`
- Resource mapping: `resources/registry.yaml`
- Combined distribution copy: `resources/tlcr/catalogue/`

A TLCR entry must contain exact copies of its canonical prompt and template. It must be updated whenever either source changes.

## User Entry Points

- [`documents/TLDR.md`](documents/TLDR.md) — quick start.
- [`documents/VAULT_SETUP.md`](documents/VAULT_SETUP.md) — vault creation and the existing `makeobsvault` helper.
- [`documents/TEMPLATE_AND_PROMPTS.md`](documents/TEMPLATE_AND_PROMPTS.md) — full resource reference.
- [`documents/LLM_INSTRUCTIONS.md`](documents/LLM_INSTRUCTIONS.md) — project scope and output behavior.
- [`tlcr/TLCR.md`](tlcr/TLCR.md) — combined prompt/template catalogue.
- [`template_overview/template_overview_index.md`](template_overview/template_overview_index.md) — template inventory.
