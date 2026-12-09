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
