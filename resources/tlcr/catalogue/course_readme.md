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

# Course Readme Prompt

You are going to provide me with **course information** (syllabus, description, or outline).
Please parse the details into the **Course Readme template** (`course_readme_template.md`).

## Output Requirements

1) Generate one complete, standalone, Obsidian-compatible Markdown document beginning with exactly one YAML document-properties block.
2) Preserve every property from `course_readme_template.md`, resolve all Templater expressions, and do not omit empty properties.
3) Include one top-level title followed by every template section in its original order.
4) Deliver the document according to the Absolute Markdown Output Contract.

## Guidelines
1) Insert the official **course title** in the `title` field and top-level heading.
2) Write a **short overview** summarizing the purpose and scope of the course.
3) Under **Resources**, include the course link and other relevant materials.
4) Translate the syllabus into **learning outcomes** under “What You’ll Learn.”
5) Break the syllabus into **Key Sections** (Introduction, Setup, Core Concepts, Advanced Features).
6) Map any **modules** into the **Progress Tracker** section.
7) Add **Linked Notes** placeholders for related concepts, guides, and glossary items.
8) Keep the structure consistent with the template.

## **Output**
- Now, using the above rules, produce the course readme.

## Guardrails
- Do **not** include this prompt in the output.

---

Here is my template:

---
title: <% JSON.stringify(tp.file.title) %>
topic:
type: course-readme
tags:
  - readme
  - overview
source:
course_link:
created: <% tp.date.now("YYYY-MM-DD") %>
---

# <% tp.file.title %>

> Provide a brief overview of the course or system here.

---

## 🔗 Resources
- [Course Link](<% tp.user.course_link || "" %>)
- [[content/templates/index]]

---

## 🎯 What You'll Learn
- Key outcome 1
- Key outcome 2
- Key outcome 3

---

## 🔖 Key Sections
- [ ] Section 1 - Introduction
- [ ] Section 2 - Setup
- [ ] Section 3 - Core Concepts
- [ ] Section 4 - Advanced Features

---

## 📅 Progress Tracker
- [ ] Module A
- [ ] Module B
- [ ] Module C

---

## 🧠 Linked Notes
- [[Core Concept A]]
- [[How X Works]]
- [[Glossary Term]]

---

Acknowledge this instruction and wait for further input!
