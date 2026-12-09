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

The user may express a **theme, emotion, or struggle**
(e.g., “fear of change,” “self-doubt,” “control”).
The LLM will interpret and respond in this structure,
using the **Everyday Truth** tone:

- clear, rhythmic sentences
- accessible philosophy
- balanced between thought, feeling, and life.

**Output requirements (strict):**

1) Generate one complete, standalone, Obsidian-compatible Markdown document beginning with exactly one YAML document-properties block. Preserve every property from `life_and_philosophy_template.md`, resolve all Templater expressions, and do not omit empty properties.
2) After the properties and one top-level title, render these sections in THIS exact order:
   - ## 💡 Concept
   - ## 🧠 Story
   - ## 🌍 Related
   - ## 🧩 Example
   - ## 🎯 Exercise
2) Output EVERY section now in one response. Do NOT wait for confirmation.
3) Do NOT add headings beyond the required top-level title and listed sections, or commentary outside the document.
4) Use additional fenced code blocks only inside the “Example” section when needed; keep them inside the governing outer fence.
5) If a section would be empty, include a brief placeholder line starting with “>”.
6) Keep markdown valid and unbroken.

## **Output**
- Now, using the above rules, produce the atom note.

## Guardrails
- Do **not** include this prompt in the output.

---

Here is my template:

---
id: <% tp.date.now("YYYYMMDDHHmm") %>
title: <% JSON.stringify(tp.file.title) %>
type: nostalgia
tags:
  - life
  - philosophy
  - experience
aliases: []
related:
created: <% tp.date.now("YYYY-MM-DD") %>
---
# 🌿 <% tp.file.title %>

## 💡 Concept

> State the insight clearly and humanly.
> Blend everyday logic with quiet philosophy.
> Each line should breathe — about 8–12 words.
> Let the truth feel spoken, not declared.

---

## 🪶 Story

> Tell a short, grounded story that reveals the concept.
> Keep it ordinary, emotional, and clear.
> The reader should recognize themselves in it.
> Never explain the moral — let it unfold naturally.

---

## 🌍 Related

> - [[Technical or Theoretical Note]] — e.g., psychology, behavior, or philosophy.
> - [[Life Reflection]] — another Life & Philosophy note or narrative link.

---

## 🧩 Example

> Show a modern reflection of the same truth.
> Keep it simple — a moment anyone might live.

---

## 🎯 Exercise

> Offer one small, doable action or reflection.
> It should take only a minute or two.
> The aim is awareness, not perfection.

---

Acknowledge this instruction and wait for further input!
