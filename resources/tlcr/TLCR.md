---
title: DreamBase TLCR Catalogue
type: index
tags:
  - tlcr
  - prompts
  - templates
updated: 2026-12-08
---

# DreamBase TLCR Catalogue

Each TLCR entry combines the canonical prompt and its matching template into one copy-ready Markdown document.

## Quick Start

1. Choose an entry from the catalogue.
2. Copy its complete contents into an LLM conversation.
3. Wait for acknowledgement, then provide the requested subject or source material.
4. Save the returned complete Markdown document in your vault.

## Catalogue

| Resource | Entry |
| --- | --- |
| Atom | [[resources/tlcr/catalogue/atoms\|atoms]] |
| Neutron | [[resources/tlcr/catalogue/neutron\|neutron]] |
| How-To | [[resources/tlcr/catalogue/how_to\|how_to]] |
| Course Readme | [[resources/tlcr/catalogue/course_readme\|course_readme]] |
| Video to Atom | [[resources/tlcr/catalogue/video_to_atom\|video_to_atom]] |
| Meeting Transcript | [[resources/tlcr/catalogue/meeting_transcript\|meeting_transcript]] |
| Standard Operating Procedure | [[resources/tlcr/catalogue/standard_op_proc\|standard_op_proc]] |
| Troubleshooting | [[resources/tlcr/catalogue/troubleshooting\|troubleshooting]] |
| Text to Image | [[resources/tlcr/catalogue/t2i_schema_template\|t2i_schema_template]] |
| Life and Philosophy | [[resources/tlcr/catalogue/life_and_philosophy\|life_and_philosophy]] |
| Web Report | [[resources/tlcr/catalogue/web_report\|web_report]] |

## Required Response Format

Every generated response must place one complete document inside exactly one four-backtick outer `markdown` fence. The literal note inside must begin with YAML document properties and retain every template property and section. Only an actual supporting-asset download link may appear after the closing fence.
