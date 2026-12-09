---
title: DreamBase Prompts
type: folder-readme
tags:
  - prompts
  - llm
  - reference
updated: 2026-12-08
---

# DreamBase Prompts

This folder contains the canonical instructions used to turn user input into complete documents based on DreamBase templates.

## Prompt Mappings

| Prompt | Template | Purpose |
| --- | --- | --- |
| `atom.prompt.md` | `atoms_template.md` | Generate a technical Atom note. |
| `neutron.prompt.md` | `neutron_template.md` | Generate an intuitive Neutron note. |
| `how_to.prompt.md` | `how_to_template.md` | Generate a practical guide. |
| `course_readme.prompt.md` | `course_readme_template.md` | Generate a course overview. |
| `video_to_atom.prompt.md` | `video_to_atom_template.md` | Extract structured learning from video. |
| `meeting_transcript.prompt.md` | `meeting_transcript_template.md` | Structure a meeting transcript. |
| `standard_op_proc_prompt.md` | `standard_op_proc_template.md` | Generate a standard operating procedure. |
| `troubleshooting_prompt.md` | `troubleshooting_template.md` | Generate a troubleshooting record. |
| `t2i_schema.prompt.md` | `t2i_schema_template.md` | Generate a structured image prompt. |
| `life_and_philosophy_prompt.md` | `life_and_philosophy_template.md` | Generate a reflective note. |
| `web_report.prompt.md` | `web_report_template.md` | Generate an evidence-grounded report. |

`llm_project_instructions.md` is a project initializer. It establishes a vault topic and scope before document generation; it does not map to one content template.

## Prompt Rules

Every template-specific prompt must require the LLM to:

1. Return one complete, standalone Markdown document.
2. Begin with exactly one YAML document-properties block.
3. Preserve every property and section from its template.
4. Resolve Templater expressions instead of returning template code.
5. Deliver the note as literal source inside exactly one four-backtick outer `markdown` fence.
6. Keep all YAML properties and note content inside that fence, with only actual supporting-asset download links permitted after it.

When a prompt or template changes, update its matching TLCR entry in `resources/tlcr/catalogue/` and verify the mapping in [`resources/registry.yaml`](../../resources/registry.yaml).
