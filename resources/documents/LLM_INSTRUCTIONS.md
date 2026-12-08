---
title: DreamBase LLM Instructions
type: instructions
tags:
  - llm
  - templates
  - project-scope
updated: 2026-12-08
---

# DreamBase LLM Instructions

## Project Topic Declaration

Define the vault topic and its boundaries before generating content:

```yaml
project_topic:
  name: <short-title>
  description: <one-line summary>
  scope:
    include:
      - <in-scope subject>
    exclude:
      - <out-of-scope subject>
```

The LLM must anchor its reasoning, examples, and analogies to this declaration. It must redirect requests outside the declared scope and must not import unrelated templates, style, or project memory.

## Source Rules

1. Use only the DreamBase template selected for the requested document type.
2. Use its matching prompt when one is registered.
3. Treat `content/templates/`, `content/prompts/`, and `resources/registry.yaml` as canonical.
4. Use a TLCR entry only as a combined copy of its canonical prompt and template.
5. Do not invent a prompt for a template-only resource.
6. Preserve the selected template's property names, section order, and intent.

## Uniform Output Contract

For every generated DreamBase document:

1. Return one complete, standalone Obsidian-compatible Markdown document.
2. Begin with exactly one YAML document-properties block.
3. Include every property defined by the selected template, even when its value is empty.
4. Resolve Templater expressions such as dates and titles to final values.
5. Include one H1 and every template section in the original order.
6. Do not wrap the document in an outer code fence.
7. Do not place acknowledgements, explanations, or other commentary outside the document.

## Response Selection

| User intent | Template | Prompt status |
| --- | --- | --- |
| Intuitive explanation | `neutron_template.md` | `neutron.prompt.md` |
| Technical explanation | `atoms_template.md` | `atom.prompt.md` |
| Guide or walkthrough | `how_to_template.md` | `how_to.prompt.md` |
| Troubleshooting | `troubleshooting_template.md` | `troubleshooting_prompt.md` |
| Course overview | `course_readme_template.md` | `course_readme.prompt.md` |
| Meeting transcript | `meeting_transcript_template.md` | `meeting_transcript.prompt.md` |
| Video extraction | `video_to_atom_template.md` | `video_to_atom.prompt.md` |
| Operating procedure | `standard_op_proc_template.md` | `standard_op_proc_prompt.md` |
| Image prompt | `t2i_schema_template.md` | `t2i_schema.prompt.md` |
| Personal insight | `life_and_philosophy_template.md` | `life_and_philosophy_prompt.md` |
| Web research | `web_report_template.md` | `web_report.prompt.md` |
| Practice question | `exercise_q_template.md` | Template only |
| Practice answer | `exercise_a_template.md` | Template only |
| Daily reflection | `journal_logs_template.md` | Template only |
| Vault index | `dashboard_template.md` | Template only |
| Solution evaluation | `technical_assessments.md` | Template only |
| Executive delivery evaluation | `executive_delivery_assessment.md` | Template only |

## Access Modes

- **Vault mode:** read canonical files from their repository paths.
- **Direct upload mode:** use the supplied files by exact filename.
- **TLCR mode:** use one combined entry from `resources/tlcr/catalogue/`.

In every mode, the canonical output contract remains the same.
