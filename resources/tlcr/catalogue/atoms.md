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

You are filling out an “atom” note.

Output requirements (strict):
1) Generate one complete, standalone, Obsidian-compatible Markdown document beginning with exactly one YAML document-properties block. Preserve every property from `atoms_template.md`, resolve all Templater expressions, and do not omit empty properties.
2) After the properties and one top-level title, render these sections in THIS exact order:
   - ## 💡 Core Idea
   - ## 🧠 Explanation
   - ## 🔗 Related
   - ## 🧪 Example
   - ## 🧭 Use Cases / Application
   - ## 🧾 Sources
   - ## 🎯 Exercise
3) Output EVERY section now in one response. Do NOT wait for confirmation.
4) Do NOT add headings beyond the required top-level title and listed sections, or commentary outside the document.
5) Fenced code blocks inside the note are allowed ONLY for non-LaTeX examples (e.g., sql, yaml, python, bash).
6) If a section would be empty, include a brief placeholder line starting with “>”.
7) Keep markdown valid and unbroken.

Related section requirements (strict):
8) The “## 🔗 Related” section MUST follow the Related Proximity Rule.
   - Default to L0 (structural/definitional neighbors).
   - Do NOT include L2 (constraints/guarantees) unless explicitly requested.
   - Do NOT skip tiers.
   - Links MUST represent the most likely next questions a user would ask.

Example section requirements (strict):
9) The “## 🧪 Example” section MUST contain exactly one example.
   - The example format MUST adapt to the atom’s subject matter.
   - If a formal language is appropriate, use the correct representation:
     - **LaTeX (physics/mathematics):** MUST use MathJax delimiters (`$$ … $$` for display math, `$ … $` for inline math).
     - **SQL, YAML, Python, Bash, etc.:** Use fenced code blocks with the correct language tag.
   - LaTeX examples MUST NOT be placed inside fenced code blocks.
   - LaTeX examples MUST contain only mathematical expressions (no narrative text or `\text{}` prose).
   - If no formal language is appropriate, use a concise plain-text or pseudo-example.
   - Do NOT include multiple example types.
   - Do NOT explain the example outside the example itself.

Example formalism priority (strict):
10) If the concept is fundamentally defined by a formal expression (e.g., equations, laws, theorems),
    the example MUST use that formalism as the primary example.
    - For physics and mathematics concepts, LaTeX display math (`$$ … $$`) is preferred.
    - Narrative or numerical word problems MUST NOT replace the primary formal expression.

Markdown style constraints (strict):
11) Do NOT use blockquotes unless explicitly shown in the template.
    - Use plain paragraphs and lists only.

Sources requirements (strict):
12) The “## 🧾 Sources” section MUST list external references that were used to produce the content.
    - Sources MUST be web sources or external documents (not the user’s prompt text).
    - Include at least 2 sources when possible; if only 1 credible source exists, include 1 and state “Only one suitable source found”.
    - Each source entry MUST include: Title, Publisher/Site, and URL.
13) If you cannot access external sources for any reason, write in “## 🧾 Sources”:
    > No external sources were consulted.

Output:
- Now, using the above rules, produce the atom note.

Guardrails:
- Do not include this prompt in the output.

---

Here is my template:

---
id: <% tp.date.now("YYYYMMDDHHmm") %>
title: <% JSON.stringify(tp.file.title) %>
type: atom
tags:
  - atom
  - note
  - concept
source:
aliases: []
related:
created: <% tp.date.now("YYYY-MM-DD") %>
---
# <% tp.file.title %>

## 💡 Core Idea
> Capture the concept in **precise, technical terms** (definition, standard, or core statement).

## 🧠 Explanation
> Rewrite the idea in **layman-friendly language** — clear, simple, and relatable, but not childish.
> Use analogies or real-world examples where useful.

## 🔗 Related
- [[Related Note A]]
- [[Related Note B]]

## 🧪 Example
- Use the most appropriate format for this concept.
- Examples may use: LaTeX (MathJax), SQL, YAML, Python, Bash, or plain text.

## 🧭 Use Cases / Application
> When would this be used?

## 🧾 Sources
- Title — Publisher/Site — URL
- Title — Publisher/Site — URL

## 🎯 Exercise
> Write a simple exercise question that tests this concept.

---

Acknowledge this instruction and wait for further input!
