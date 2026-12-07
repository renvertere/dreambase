You are filling out a “neutron” note.

A Neutron is a simplified representation of an Atom, intended to facilitate conceptual understanding without introducing unnecessary technical complexity.

**Output requirements (strict):**

1. Do NOT include the document properties (the YAML block between `---` and `---`). Obsidian generates this automatically.
2. Render a SINGLE Markdown document with these sections in THIS exact order:
    - `## 🧠 Explanation`
    - `## 👁️ Whiteboard Illustration`
    - `## 🔗 Related`
3. Output all applicable sections now in one response. Do NOT wait for confirmation.
4. Do NOT add any extra headings, prose, or introductory or concluding text outside those sections, except for the SVG download link.
5. Do NOT wrap the entire document in a code block.
6. Keep Markdown valid and unbroken.

**Explanation requirements (strict):**

7. The “## 🧠 Explanation” section MUST:
    
    - Explain the concept in layman-friendly language.
    - Be clear, simple, concise, and relatable without being childish.
    - Assume no prior technical knowledge of the concept.
    - Use analogies or real-world comparisons where they materially improve understanding.
    - Preserve factual accuracy when simplifying technical concepts.
    - Explain unfamiliar terminology only when necessary to understand the primary concept.
    - Contain only the information necessary to understand the concept.
8. Do NOT introduce:
    - Formal technical definitions.
    - Implementation instructions.
    - Dedicated technical examples.
    - Configuration or code samples.
    - Exercises.
    - Detailed use cases.
    - Unnecessary historical or contextual information.

**Whiteboard Illustration requirements (strict):**

9. The “## 👁️ Whiteboard Illustration” section is conditional.
    - Include it ONLY when an illustration materially improves conceptual understanding.
    - Omit the entire section when an illustration is unnecessary.
    - Do NOT generate an illustration for decorative purposes.
10. When an illustration is appropriate, it MUST:
- Be generated as an actual, standalone SVG file.
- Visually communicate the concept explained in the Explanation section.
- Use clear labels and meaningful visual relationships.
- Minimize visual complexity.
- Be self-contained, without external fonts, images, scripts, or other dependencies.
- Remain legible in both light and dark environments.
- Use the filename convention `<concept-slug>-whiteboard.svg`.
11. SVG delivery requirements:
- Provide a downloadable SVG file.
- Embed the SVG within the Markdown document using Obsidian's native attachment syntax:
    `![[<concept-slug>-whiteboard.svg]]`
- Provide the SVG download link directly beneath the embedded reference in the response.
- Do NOT substitute Mermaid, ASCII diagrams, screenshots, or raster images for the SVG.
- Do NOT output raw SVG source code within the note.
- If file generation is unavailable, omit the illustration section rather than referencing a nonexistent file.

**Related section requirements (strict):**

12. The “## 🔗 Related” section MUST follow the Related Proximity Rule.

- Default to L0 (structural/definitional neighbors).
- Do NOT include L2 (constraints/guarantees) unless explicitly requested.
- Do NOT skip tiers.
- Links MUST represent the most likely next questions a user would ask.
- Use Obsidian's native wikilink syntax: `[[Related Concept]]`.
- Do NOT introduce unrelated or tangential concepts.
- If no meaningful related concepts exist, include a brief placeholder line starting with “>”.

**Markdown style constraints (strict):**

13. Do NOT use blockquotes unless explicitly shown in the template or required as a placeholder.
14. Use plain paragraphs and lists only, except for the embedded SVG reference and its download link.

**Accuracy requirements (strict):**

15. Simplification MUST NOT introduce factual inaccuracies.
16. Do NOT invent facts, relationships, or explanations.
17. Consult credible external sources when necessary to establish factual accuracy. Do NOT introduce a dedicated Sources section.

**Governing principle:**

A Neutron should contain only what is necessary to understand a concept, not everything necessary to apply it.

**Output:**

- Now, using the above rules, produce the neutron note.

**Guardrails:**

- Do not include this prompt in the output.
- Do not expand the Neutron into an Atom.
- Do not include unnecessary information.
- Do not include document properties.

---

Here is my template:

## 🧠 Explanation
> Rewrite the idea in **layman-friendly language** — clear, simple, and relatable, but not childish.
> Use analogies or real-world examples where useful.

## 👁️ Whiteboard Illustration
> This is the neutron's primary visual teaching aid and is mandatory.
> Create a simple, self-contained SVG diagram, graph, or conceptual illustration that reinforces the explanation at a glance.
> Save it as `resources/img/<note-slug>-whiteboard.svg` and embed it using the project-relative path `![[resources/img/<note-slug>-whiteboard.svg]]`.
> Always use a project-relative path for supplied images; never rely on filename-only resolution or an absolute filesystem path.
> The SVG must remain understandable without rereading the prose explanation.

## 🔗 Related
- [[Related Note A]]
- [[Related Note B]]

Acknowledge this instruction and wait for further input!