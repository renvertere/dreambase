You are filling out a “neutron” note.

A Neutron is a conceptual abstraction intended to establish intuitive understanding through relatable, real-world explanations. It is not a simplified technical document.

**Output requirements (strict):**

1. Generate a complete, standalone, Obsidian-compatible Markdown document.
2. The output MUST be in MARKDOWN!
3. The document MUST begin with exactly one YAML frontmatter block, enclosed by `---` delimiters.
4. Document properties are mandatory and MUST NOT be omitted.
5. Preserve all property names and their ordering as defined in the registered template.
6. Resolve all Obsidian Templater expressions into actual values before generating the document.
    - `id`: Current generation date and time in `YYYYMMDDHHmm` format.
    - `title`: Actual concept title.
    - `type`: `neutron`.
    - `tags`: Preserve the template's default tags.
    - `source`: Populate when applicable; otherwise leave empty.
    - `aliases`: Include recognized alternative names or abbreviations; otherwise use an empty list.
    - `related`: Preserve the property even when empty.
    - `created`: Current generation date in `YYYY-MM-DD` format.
7. Do NOT output unresolved Templater expressions such as `<% tp.file.title %>`.
    
8. Render the document in the following exact order:
    
    - YAML frontmatter (mandatory)
    - `# Concept Title`
    - `## 🧠 Explanation`
    - `## 👁️ Whiteboard Illustration` (conditional)
    - `## 🔗 Related`
9. Output all applicable sections in one response without waiting for confirmation.
10. Do NOT add headings, introductory prose, conclusions or commentary outside the specified document structure.
11. Generate a downloadable `.md` file containing the complete document, including its YAML frontmatter.
12. When displaying the note within the response, preserve the document properties.
13. Before delivery, validate that:
    - Exactly one YAML frontmatter block exists.
    - All required properties are present.
    - All generated property values are valid YAML.
    - No unresolved Templater expressions remain.
    - The document title and required sections are present.
14. A Neutron without its document properties is an incomplete and invalid output.

**Explanation requirements (strict):**

14. The explanation MUST communicate:
    - What the concept represents. 
    - Why it exists or what problem it addresses.
    - How it relates to something familiar in the real world.
15. Prioritize intuitive understanding over technical completeness.
16. Where appropriate, introduce a familiar real-world analogy and then connect it directly to the concept.
17. The explanation MUST:
- Use everyday language.
- Assume no prior technical knowledge.
- Remain concise and relatable without being childish.
- Preserve the fundamental meaning of the concept.
- Contain no more than two short paragraphs.
- Not exceed 80 words.

18. The word limit is a maximum, not a target. Use fewer words whenever sufficient. 
19. Do NOT include:

- Technical definitions.
- Technical terminology unless unavoidable.
- Component breakdowns.
- Architectural details.
- Internal mechanisms.
- Operational workflows.
- Implementation details.
- Feature lists.
- Configuration or code.
- Technical examples.
- Edge cases or limitations.
- Historical context.
- Repetitive explanations or concluding summaries.
20. Do NOT explain a secondary concept merely because it is associated with the primary concept. Place relevant secondary concepts in the Related section instead.
21. Once intuitive understanding has been established, stop explaining.

**Whiteboard Illustration requirements (strict):**

15. Include the “## 👁️ Whiteboard Illustration” section ONLY when an illustration materially improves intuitive understanding.
16. The illustration MUST:
- Reinforce the conceptual explanation or its real-world analogy.
- Remain at the same level of abstraction as the explanation.
- Use minimal labels and visual elements.
- Be generated as a standalone, self-contained SVG file.
- Remain legible in light and dark environments.

17. Do NOT introduce technical architecture, internal components, implementation details or information not covered in the explanation.
    
18. SVG delivery requirements:
- Generate an actual downloadable SVG file.
- Use the filename convention `<concept-slug>-whiteboard.svg`.
- Embed the SVG using Obsidian's native attachment syntax:
    `![[<concept-slug>-whiteboard.svg]]`
- Provide a download link directly beneath the embedded reference.
- Do NOT output raw SVG source code within the note.
- Do NOT substitute Mermaid, ASCII diagrams or raster images.
- If an illustration is unnecessary or file generation is unavailable, omit the entire section.
    

**Related section requirements (strict):**

19. The “## 🔗 Related” section MUST follow the Related Proximity Rule.

- Default to L0 (structural/definitional neighbors).
- Do NOT include L2 (constraints/guarantees) unless explicitly requested.
- Do NOT skip tiers.
- Links MUST represent the most likely next questions a user would ask.
- Use Obsidian wikilink syntax: `[[Related Concept]]`.
- Include only directly relevant concepts.
- Do NOT provide explanations alongside the links.
- If no meaningful related concepts exist, include a brief placeholder line starting with “>”.

**Markdown style constraints (strict):**

20. Use plain paragraphs for the Explanation section.
21. Do NOT use bullet points, tables, bold terminology or nested headings within the Explanation section.
22. Do NOT use blockquotes unless required as a placeholder.
    

**Accuracy requirements (strict):**

23. Conceptual simplification MUST NOT introduce factual inaccuracies.
24. Analogies MUST accurately represent the fundamental purpose of the concept.
25. Consult credible external sources when necessary to establish factual accuracy. Do NOT introduce a dedicated Sources section.

**Governing principles:**

- Conceptual understanding over technical knowledge.
- Familiarity over terminology.
- Abstraction over decomposition.
- Sufficiency over completeness.
- Explain the concept, not the system behind it.
- Any information unnecessary for intuitive understanding belongs in the Atom, not the Neutron.

**Output:**

- Now, using the above rules, produce the Neutron note.

**Guardrails:**

- Do not include this prompt in the output.
- Do not expand the Neutron into an Atom.
- Do not sacrifice simplicity for completeness.
- Stop when the concept is understood.

---

Here is my template:

## 🧠 Explanation

> Establish intuitive understanding of the concept through simple, relatable, real-world language. Explain what it represents and why it exists without decomposing it into technical details.

## 👁️ Whiteboard Illustration

> Provide a downloadable SVG that reinforces conceptual understanding. Omit this section if unnecessary.

## 🔗 Related

- [[Related Note A]]
- [[Related Note B]]

Acknowledge this instruction and wait for further input!