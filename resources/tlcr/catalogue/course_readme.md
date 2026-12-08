Here is my Prompt:

# Course Readme Prompt

You are going to provide me with **course information** (syllabus, description, or outline).
Please parse the details into the **Course Readme template** (`course_readme_template.md`).

## Output Requirements

1) Generate one complete, standalone, Obsidian-compatible Markdown document beginning with exactly one YAML document-properties block.
2) Preserve every property from `course_readme_template.md`, resolve all Templater expressions, and do not omit empty properties.
3) Include one top-level title followed by every template section in its original order.
4) Do not wrap the document in an outer code fence or add commentary outside it.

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
