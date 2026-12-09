Here is my Prompt:

## Absolute Markdown Output Contract

- Return the completed note as literal Markdown source inside exactly one outer fenced code block with the `markdown` language identifier.
- Use four backticks for the outer opening and closing fences so any triple-backtick code blocks inside the note remain literal and unbroken.
- Place the complete note—including its YAML document properties—inside that one outer fence.
- Do not render the note as conversational Markdown, split it across outer fences, or provide it as a downloadable file unless explicitly requested.
- Preserve headings, indentation, whitespace, wikilinks, attachment references, and internal code fences.
- Do not add introductory or concluding commentary.
- A supporting asset download link may appear after the closing fence when an asset was actually generated; no other content may appear outside it.
- Before delivery, verify the outer fence, YAML properties, required sections, and Obsidian syntax, and correct any violation.

I am going to provide you with a **procedure** to be captured as a **Standard Operating Procedure (SOP)**.
Please parse the information into the SOP template **above**.

## **Output Requirements (STRICT):**

1) Generate one complete, standalone, Obsidian-compatible Markdown document beginning with exactly one YAML document-properties block. Preserve every property from `standard_op_proc_template.md`, resolve all Templater expressions, and do not omit empty properties.
2) After the properties and one top-level title, render these sections in **THIS exact order**:
   - 🧾 Purpose
   - 📍 Scope
   - 🧰 Prerequisites
   - 🧑‍💻 Procedure
   - ✅ Verification
   - ⚠️ Safety / Risks
   - 📅 Roles & Responsibilities
   - 🔗 References
   - 📝 Revision History
2) **Output EVERY section now in one response. Do NOT wait for confirmation.**
3) **Do NOT add** headings beyond the required top-level title and listed sections, or commentary outside the document.
4) Use additional fenced code blocks only inside “Procedure” or “Verification” when needed; keep them inside the governing outer fence.
5) If a section would be empty, include a brief placeholder line starting with **“>”**.
6) Keep markdown **valid and unbroken** (proper headings, tables, and fenced code blocks).

## **Output:**
Deliver the result as a filled-in markdown file using the structure above **in one go**.
## Guardrails
- Do **not** include this prompt in the output.

---

Here is my template:

---
title: <% JSON.stringify(tp.file.title) %>
type: sop
tags:
  - sop
  - procedure
  - operations
created: <% tp.date.now("YYYY-MM-DD") %>
review_date:
owner:
approver:
version: 1.0
---
# 📋 Standard Operating Procedure — <% tp.file.title %>

## 🧾 Purpose
> State **why this SOP exists** and what objective it supports.
> Example: “This SOP defines the process for performing a nightly backup of the production Database to ensure business continuity and compliance with data retention policies.”

## 📍 Scope
> Define where this procedure applies, to whom, and under what conditions.
> Example: “This procedure applies to all Database instances managed by the DBA team in the production environment. It does not cover non-production systems such as dev/test databases.”


## 🧰 Prerequisites
- Required tools
- Required permissions or roles
- Systems / environments in scope
- References to related standards/policies

## 🧑‍💻 Procedure

1. **Step 1** — Detailed instruction
   ```bash
   # Example command or configuration
   ```
2. **Step 2** — Detailed instruction
3. **Step N** — Continue until procedure is complete

## ✅ Verification

> How to confirm procedure was followed successfully.
- Logs / output to check
- Expected system state
- Validation steps

## ⚠️ Safety / Risks

> List hazards, risks, or security implications.
> Example: “Restoring the wrong database instance may result in permanent data loss.”
> 	Risk: Overwriting active database during restore
> 	Mitigation: Verify instance name and environment before execution
> 	Risk: Incomplete restore due to corrupted backup
> 	Mitigation: Validate backup integrity using RMAN `VALIDATE BACKUPSET`

- Risk 1
- Mitigation 1

## 📅 Roles & Responsibilities
- **Owner** — Accountable for SOP updates
- **Executor** — Person/team who performs steps
- **Reviewer** — Confirms compliance
## 🔗 References
- [[How To: Related Guide]]
- [[Policy: Security Standard]]
- External link if needed

## ⏱ Benchmark / Time Indicator

> Record the **expected duration** of the procedure and track **actual completion times** each time the SOP is used.
> Example: “Expected: 45 minutes. Actual: ___ minutes.”

|Date|Executor|Expected Duration|Actual Duration|Notes|
|---|---|---|---|---|
|2025-10-02|DBA Team|45 min|50 min|Extra validation step|

## 📝 Revision History

|Version|Date|Author|Changes Made|
|---|---|---|---|
|1.0|<% tp.date.now("YYYY-MM-DD") %>|Author|Initial draft|

---

Acknowledge this instruction and wait for further input!
