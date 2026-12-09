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

I am going to provide you with a question on how to achieve an objective.
Please parse the information into the How To template above.

**OUTPUT REQUIREMENTS (STRICT):**

1) Generate one complete, standalone, Obsidian-compatible Markdown document beginning with exactly one YAML document-properties block. Preserve every property from `how_to_template.md`, resolve all Templater expressions, and do not omit empty properties.
2) After the properties and one top-level title, render these sections in THIS exact order:
    - ## 🧾 Summary
    - ## 🧰 Prerequisites
    - ## 🧑‍💻 Steps
    - ## ✅ Verification
    - ## 🔗 Related Notes

2) Output EVERY section now in one response. Do NOT wait for confirmation.
3) Do NOT add headings beyond the required top-level title and listed sections, or commentary outside the document.
4) Use additional fenced code blocks only inside the “Steps” section when needed; keep them inside the governing outer fence.
5) If a section would be empty, include a brief placeholder line starting with “>”.
6) Keep markdown valid and unbroken.

## **Output**
- Now, using the above rules, produce the how to guide.

## Guardrails
- Do **not** include this prompt in the output.

---

Here is my template:

---
title: <% JSON.stringify(tp.file.title) %>
type: how_to
tags:
  - guide
  - how_to
created: <% tp.date.now("YYYY-MM-DD") %>
source:
related:
---
# 🛠️ <% tp.file.title %>

## 🧾 Summary
> Brief description of what this guide helps you accomplish.

## 🧰 Prerequisites
- Requirement 1
- Requirement 2
- Accounts / permissions / tools

## 🧑‍💻 Steps

1. **Steps ** — Describe the action
   ```sql
   # Command or configuration here
```

## ✅ Verification

> How do you know it's working?
> Include test commands or outputs.


## 🔗 Related Notes
[[Concept: Target System]]
[[README: Related Course]]
[[Troubleshooting Guide (if any)]]

---

Acknowledge this instruction and wait for further input!
