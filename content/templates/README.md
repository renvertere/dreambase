---
title: DreamBase Templates
type: folder-readme
tags:
  - templates
  - obsidian
  - reference
updated: 2026-12-08
---

# DreamBase Templates

This folder contains the canonical Obsidian document structures used by DreamBase. Templates define document properties, headings, section order, placeholders, and any Templater or Dataview behavior.

## Active Templates

| Template | Purpose |
| --- | --- |
| `atoms_template.md` | Capture one precise technical concept. |
| `neutron_template.md` | Explain a concept intuitively without unnecessary technical depth. |
| `how_to_template.md` | Document a repeatable workflow. |
| `course_readme_template.md` | Organize a course or learning path. |
| `video_to_atom_template.md` | Extract a structured learning path and normalized concepts from video. |
| `meeting_transcript_template.md` | Record meeting context, discussion, and actions. |
| `standard_op_proc_template.md` | Define a controlled operational procedure. |
| `troubleshooting_template.md` | Record a problem, investigation, solution, and verification. |
| `t2i_schema_template.md` | Structure a text-to-image prompt. |
| `life_and_philosophy_template.md` | Capture personal insight, experience, and reflection. |
| `web_report_template.md` | Produce an evidence-grounded research report. |
| `dashboard_template.md` | Provide vault navigation through Dataview indexes. |
| `exercise_q_template.md` | Define a practice question or requirement. |
| `exercise_a_template.md` | Record execution, observations, and outcomes. |
| `journal_logs_template.md` | Capture daily objectives, work, and reflection. |
| `technical_assessments.md` | Evaluate a proposed technical or business solution. |
| `executive_delivery_assessment.md` | Assess delivery effort, dependencies, risks, and decisions. |

## Work in Progress

The `wip/` folder contains the unregistered ISO policy-to-SOW prototypes:

- `wip/iso-to-sow.md`
- `wip/iso-to-sow-high.md`

These files are preserved for development but are not active Template/Prompt/TLCR sets.

## Template Rules

- Begin with one YAML document-properties block.
- Use one H1 document title followed by subordinate sections.
- Use Templater expressions only where Obsidian must supply a dynamic value.
- Keep canonical filenames unchanged unless every Prompt, TLCR, registry, and documentation reference is updated with them.
- Do not add scripts or runtime dependencies.

The canonical resource mappings are recorded in [`resources/registry.yaml`](../../resources/registry.yaml).
