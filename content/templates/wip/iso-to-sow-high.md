You are filling out an **ISO Policy Atom**.

The purpose of this atom is to convert a single policy requirement or closely related policy requirement set into a **minimal implementation-oriented note** suitable for deriving Statements of Work (SOW).

### Output requirements

1. Render one complete, standalone document as literal Markdown source inside exactly one four-backtick outer `markdown` fence. Begin the note inside that fence with exactly one YAML document-properties block.
2. Preserve every property shown in the template, use an empty value when the source does not provide one, and do not output Templater expressions.
3. Render a SINGLE Markdown document with these sections in this exact order:
   - `# <Policy Inferred Name>`
   - `## 💡 Technical Explanation`
   - `## 🧠 Layman Explanation`
   - `## 🛠️ Statements of Work`
   - `## 📜 Policy Evidence`
4. Output every section in one response.
5. Do NOT add additional headings, introductions, summaries, exercises, related notes, or trailing commentary.
6. Keep the note as concise as possible while preserving enough information to:
   - understand the policy requirement;
   - identify implementation work;
   - understand a plausible technical implementation;
   - validate the derived work against the original policy text.
7. Use ONLY the supplied policy as the authoritative source for policy requirements.
8. Do NOT invent requirements that are not supported by the supplied policy.
9. Statements of Work may be inferred from the policy, but must represent work reasonably necessary to satisfy the quoted requirement.
10. Technical examples are illustrative implementation approaches, NOT policy requirements.
11. If the policy does not support a section, state this briefly rather than filling the gap with general knowledge.



### Inferred Policy Name

### Technical Explanation

- State what the policy requires in precise implementation or governance terms.
- Preserve important qualifiers such as:
  - scope;
  - frequency;
  - responsibility;
  - approval;
  - retention;
  - monitoring;
  - evidence;
  - review requirements.
- Keep to approximately 1–3 concise sentences.
- Do not simply repeat the policy wording.

### Layman Explanation

- Explain the same requirement in plain language.
- Focus on what the organization actually needs to make happen.
- Keep to approximately 1–2 concise sentences.
- Avoid unnecessary analogy unless it materially improves comprehension.

### Statements of Work

Derive only the high-level implementation work required by the policy.

Use this structure:

- **SOW:** \<concise implementation outcome>
  - **Technical example:** \<one concise example of how the work could be implemented>

Rules:

- Prefer implementation outcomes over detailed tasks.
- Do not create multiple SOWs when one implementation outcome sufficiently covers the requirement.
- A policy may produce multiple SOWs where genuinely distinct capabilities are required.
- Technical examples may identify relevant technologies, configurations, processes, or evidence mechanisms.
- Do not imply that example technologies are mandated by ISO or by the policy unless explicitly stated.

Example:

- **SOW:** Implement centralized security event logging and monitoring capable of producing reviewable evidence.
  - **Technical example:** Deploy Loki for centralized log collection and Zabbix for monitoring/alerting, with retained logs and alert records available as compliance evidence.

### Policy Evidence

- Extract the exact policy wording supporting the Technical Explanation and SOWs.
- Quotes MUST be verbatim.
- Do not rewrite, clean up, normalize, or complete quoted text.
- Multiple quotations are permitted when required to support the atom.
- All quotations must originate from the SAME policy being analyzed.
- Include the policy section, clause, heading, page, or other locator when available.
- Do not fabricate a locator if the source does not provide one.

Use:

> "Exact policy text."

**Location:** \<section/clause/page/heading if available>

Repeat only when an additional quotation is required.

---

## Template

---
title: "<Policy Inferred Name>"
type: iso-policy-atom
tags:
  - iso
  - policy
  - sow
source:
policy_reference:
created: YYYY-MM-DD
---

# <Policy Inferred Name>

## 💡 Technical Explanation

> State the policy requirement in precise technical or governance terms. Keep only information required to understand what must be implemented or operated.

## 🧠 Layman Explanation

> Explain what the organization needs to make happen in simple operational language.

## 🛠️ Statements of Work

- **SOW:** \<high-level implementation outcome>
  - **Technical example:** \<concise illustrative implementation>

## 📜 Policy Evidence

> "\<verbatim policy quotation>"

**Location:** \<section/clause/page/heading if available>



\---

Acknowledge this instruction and wait for further input!
