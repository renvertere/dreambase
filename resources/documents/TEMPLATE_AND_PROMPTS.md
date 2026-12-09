---
title: DreamBase Templates and Prompts
type: reference
tags:
  - templates
  - prompts
  - tlcr
updated: 2026-12-08
---

# DreamBase Templates and Prompts

DreamBase provides 17 active Obsidian templates. Eleven have a complete Template/Prompt/TLCR set; six currently operate as template-only resources. Two additional ISO policy-to-SOW prototypes are preserved under `content/templates/wip/` and are not yet registered as active resources.

## Complete Resource Sets

| Resource | Intended use | Template | Prompt | TLCR |
| --- | --- | --- | --- | --- |
| Atom | Capture one precise technical concept | `atoms_template.md` | `atom.prompt.md` | `atoms.md` |
| Neutron | Build intuitive understanding before technical depth | `neutron_template.md` | `neutron.prompt.md` | `neutron.md` |
| How-To | Document a repeatable workflow | `how_to_template.md` | `how_to.prompt.md` | `how_to.md` |
| Course Readme | Organize a course or learning path | `course_readme_template.md` | `course_readme.prompt.md` | `course_readme.md` |
| Video to Atom | Extract indexed knowledge from video | `video_to_atom_template.md` | `video_to_atom.prompt.md` | `video_to_atom.md` |
| Meeting Transcript | Structure meeting records and actions | `meeting_transcript_template.md` | `meeting_transcript.prompt.md` | `meeting_transcript.md` |
| Standard Operating Procedure | Standardize recurring operations | `standard_op_proc_template.md` | `standard_op_proc_prompt.md` | `standard_op_proc.md` |
| Troubleshooting | Record diagnosis, resolution, and verification | `troubleshooting_template.md` | `troubleshooting_prompt.md` | `troubleshooting.md` |
| Text to Image | Build structured image-generation prompts | `t2i_schema_template.md` | `t2i_schema.prompt.md` | `t2i_schema_template.md` |
| Life and Philosophy | Record personal insight and reflection | `life_and_philosophy_template.md` | `life_and_philosophy_prompt.md` | `life_and_philosophy.md` |
| Web Report | Produce an evidence-grounded research report | `web_report_template.md` | `web_report.prompt.md` | `web_report.md` |

## Template-Only Resources

| Resource | Intended use | Template |
| --- | --- | --- |
| Dashboard | Navigate a vault with Obsidian and Dataview | `dashboard_template.md` |
| Exercise Question | Define a practice requirement | `exercise_q_template.md` |
| Exercise Answer | Record manual execution and outcomes | `exercise_a_template.md` |
| Journal Log | Track daily objectives and reflection | `journal_logs_template.md` |
| Solution Assessment | Evaluate a proposed solution | `technical_assessments.md` |
| Executive Delivery Assessment | Assess effort, dependencies, risk, and decisions | `executive_delivery_assessment.md` |

## Canonical Locations

- Templates: `content/templates/`
- Prompts: `content/prompts/`
- TLCR catalogue: `resources/tlcr/catalogue/`
- Resource registry: `resources/registry.yaml`

## Uniform Output Contract

Every prompt-backed response must:

1. Return one complete, standalone Obsidian-compatible Markdown document.
2. Begin with exactly one YAML document-properties block.
3. Preserve every property from the selected template, including properties with empty values.
4. Resolve all Templater expressions to final values instead of returning template code.
5. Include one H1 and every section from the selected template in the same order.
6. Place the entire note inside exactly one four-backtick outer `markdown` fence so it is delivered as literal source.
7. Permit nothing outside the fence except an actual supporting-asset download link.

Template-only resources remain valid and may be filled directly in Obsidian.
