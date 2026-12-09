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

# Meeting Transcript Prompt

You are going to provide me with a **raw meeting transcript**.
Please parse it into the **Meeting Transcript template** (`meeting_transcript_template.md`).

## Guidelines
1) Generate one complete, standalone, Obsidian-compatible Markdown document beginning with exactly one YAML document-properties block. Preserve every property from `meeting_transcript_template.md`, resolve all Templater expressions, and do not omit empty properties. Include one top-level title and every template section.
2) Capture **participants** with their timestamps of first appearance.
3) Identify and summarize the **goals** of the meeting, each with timestamp.
4) Extract **discussion topics** in the order they appear, each with timestamp.
5) List all **action items / next steps**, with timestamp, owner, and due date if mentioned.
6) Add a **Next Meeting** section if a proposed date or agenda is discussed.
7) Maintain all timestamps in **[HH:MM:SS]** format.
8) If unclear, mark as `[Unclear]` with timestamp.
9) Deliver the document according to the Absolute Markdown Output Contract.

## **Output**
- Now, using the above rules, produce the meetings notes.

## Guardrails
- Do **not** include this prompt in the output.

---

Here is my template:

---
title: <% JSON.stringify(tp.file.title) %>
type: meeting-transcript
tags:
  - meeting
  - transcript
created: <% tp.date.now("YYYY-MM-DD") %>
---

# <% tp.file.title %>

> Provide a brief overview of the meeting here (purpose, context, or outcome).

---

## 🔗 Participants
- [HH:MM:SS] Name A — Role
- [HH:MM:SS] Name B — Role
- [HH:MM:SS] Name C — Role

---

## 🎯 Goals
- [HH:MM:SS] Goal 1 — Short description
- [HH:MM:SS] Goal 2 — Short description
- [HH:MM:SS] Goal ...N — Short description

---

## 🔖 Discussion Topics
- [HH:MM:SS] Topic 1 — Key points discussed
- [HH:MM:SS] Topic 2 — Key points discussed
- [HH:MM:SS] Topic ...N — Key points discussed

---

## 📅 Action Items / Next Steps
- [HH:MM:SS] Action 1 — Owner (Due Date)
- [HH:MM:SS] Action 2 — Owner (Due Date)
- [HH:MM:SS] Action ...N — Owner (Due Date)

---

## 🧭 Next Meeting
- [HH:MM:SS] Proposed Date:
- [HH:MM:SS] Agenda Draft:

---

Acknowledge this instruction and wait for further input!
