---
title: DreamBase Template Overview
type: index
tags:
  - dashboard
  - index
  - templates
created: 2025-10-12
updated: 2026-12-08
---

# DreamBase Template Overview

This index lists every template currently included in DreamBase. A complete resource set has a canonical template, a matching prompt, and a combined TLCR catalogue entry. Template-only resources are still valid; they are intended for direct use in Obsidian and do not yet have a prompt or TLCR entry.

## Complete Template/Prompt/TLCR Sets

| Resource | Template | Prompt | TLCR |
| --- | --- | --- | --- |
| Atom | `atoms_template.md` | `atom.prompt.md` | `atoms.md` |
| Neutron | `neutron_template.md` | `neutron.prompt.md` | `neutron.md` |
| How-To | `how_to_template.md` | `how_to.prompt.md` | `how_to.md` |
| Course Readme | `course_readme_template.md` | `course_readme.prompt.md` | `course_readme.md` |
| Video to Atom | `video_to_atom_template.md` | `video_to_atom.prompt.md` | `video_to_atom.md` |
| Meeting Transcript | `meeting_transcript_template.md` | `meeting_transcript.prompt.md` | `meeting_transcript.md` |
| Standard Operating Procedure | `standard_op_proc_template.md` | `standard_op_proc_prompt.md` | `standard_op_proc.md` |
| Troubleshooting | `troubleshooting_template.md` | `troubleshooting_prompt.md` | `troubleshooting.md` |
| Text to Image | `t2i_schema_template.md` | `t2i_schema.prompt.md` | `t2i_schema_template.md` |
| Life and Philosophy | `life_and_philosophy_template.md` | `life_and_philosophy_prompt.md` | `life_and_philosophy.md` |
| Web Report | `web_report_template.md` | `web_report.prompt.md` | `web_report.md` |

## Template-Only Resources

| Resource | Template | Purpose |
| --- | --- | --- |
| Dashboard | `dashboard_template.md` | Vault navigation and Dataview indexes |
| Exercise Question | `exercise_q_template.md` | Practice questions and requirements |
| Exercise Answer | `exercise_a_template.md` | Manual execution logs and outcomes |
| Journal Log | `journal_logs_template.md` | Daily objectives, activity, and reflection |
| Solution Assessment | `technical_assessments.md` | Technical or business solution evaluation |
| Executive Delivery Assessment | `executive_delivery_assessment.md` | Executive delivery planning and decisions |

## Output Contract

When an LLM uses a DreamBase prompt, it must deliver one complete document as literal Markdown source inside exactly one four-backtick outer `markdown` fence. The note inside must begin with YAML document properties, preserve every template property, resolve Templater expressions, and include the full template structure. Only an actual supporting-asset download link may follow the closing fence.

## Work-in-Progress Resources

The following prototypes are preserved under `content/templates/wip/` but are not registered as active resources:

- `iso-to-sow.md`
- `iso-to-sow-high.md`

## Locations

- Templates: `content/templates/`
- Prompts: `content/prompts/`
- Combined TLCR entries: `resources/tlcr/catalogue/`
- Machine-readable mapping: `resources/registry.yaml`
