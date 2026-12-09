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

I am going to provide you with an error message, failure log, or help request.
Please parse it into the above Troubleshooting template.

# Guidelines

1) Generate one complete, standalone, Obsidian-compatible Markdown document beginning with exactly one YAML document-properties block. Preserve every property from `troubleshooting_template.md`, resolve all Templater expressions, and do not omit empty properties. Include one top-level title and every template section.
2) Capture the **problem statement** that user provided in the prompt
3) Capture the **goal** the user wanted to achieve.
4) Write the **problem twice**: once in technical terms, once in layman’s language.
5) Use the **system load/highway analogy as a fallback** when **no clearer analogy fits**.
6) Suggest **areas of investigation** (potential causes).
7) Provide a **step-by-step practical solution**.
8) Add a verification section showing how to confirm resolution.
9) Link to related notes if applicable.
10) Deliver the document according to the Absolute Markdown Output Contract.

## **Output**
- Now, using the above rules, produce the troubleshooting guide.

## Guardrails
- Do **not** include this prompt in the output.

---

Here is my template:

---
title: <% JSON.stringify(tp.file.title) %>
type: troubleshooting
tags:
  - troubleshooting
  - guide
created: <% tp.date.now("YYYY-MM-DD") %>
---
# 🛠️ <% tp.file.title %>

## 🎯 Goal
> What was the user trying to do?
> e.g., "Start a virtual machine", "Connect to a database", "Run a command".

---

## ⚠️ Problem (Technical)
> Describe the issue in **precise, technical terms** using the error message or observed failure.
> e.g., "Permission denied when accessing `/home/user/.local/share/locale`."

---

## 🤔 Problem (Layman)
> Translate the technical issue into **simple language**.
> e.g., "The program tried to open a folder but didn’t have the right key, so it was stopped."

---

## 🌍 Real-World Analogy
Think of the system like a **highway**:
- The **CPU** is the number of lanes.
- The **processes** are cars driving.
- A bottleneck (like permissions, missing files, or misconfiguration) is a **toll booth blocking cars**.
When the booth is blocked, no matter how many lanes exist, traffic backs up and nothing moves forward.

---

## 🔍 Areas to Investigate
- Misconfiguration in setup or environment
- Permissions or ownership problems
- Missing dependencies or paths
- Resource or network limitations

---

## 🛠️ Practical Solution
Step-by-step troubleshooting actions:

1. **Step 1** — Confirm the error context.
   ```bash
   # Example: reproduce the issue or check logs
   ```

2. **Step 2** — Investigate the suspected area.
```bash
# Example: verify file permissions, process status, or configs
```

3. **Step 3** — Apply the fix.
```bash
# Example: adjust permissions, reinstall package, restart service
```

4. **Step 4** — Retest the original goal.

## ✅ Verification

> Define how to confirm the issue is resolved.
> e.g., "Command executes successfully and produces the expected output."

## 🔗 Related Notes

- [[Similar Troubleshooting Case]]
- [[How To: Related Workflow]]
- [[Atom: Related Concept]]

---

Acknowledge this instruction and wait for further input!
