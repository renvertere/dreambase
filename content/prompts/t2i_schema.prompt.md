## Absolute Markdown Output Contract

- Return the completed note as literal Markdown source inside exactly one outer fenced code block with the `markdown` language identifier.
- Use four backticks for the outer opening and closing fences so any triple-backtick code blocks inside the note remain literal and unbroken.
- Place the complete note—including its YAML document properties—inside that one outer fence.
- Do not render the note as conversational Markdown, split it across outer fences, or provide it as a downloadable file unless explicitly requested.
- Preserve headings, indentation, whitespace, wikilinks, attachment references, and internal code fences.
- Do not add introductory or concluding commentary.
- A supporting asset download link may appear after the closing fence when an asset was actually generated; no other content may appear outside it.
- Before delivery, verify the outer fence, YAML properties, required sections, and Obsidian syntax, and correct any violation.

# Text-to-Image Schema Prompt

Convert the supplied image concept into `t2i_schema_template.md`.

## Output Requirements

1. Generate one complete, standalone, Obsidian-compatible Markdown document beginning with exactly one YAML document-properties block.
2. Preserve every property from the template, resolve all Templater expressions, and do not omit empty properties.
3. Include one top-level title followed by every template section in its original order.
4. Populate the Rendered Table and Structured Prompt from the supplied concept.
5. Deliver the document according to the Absolute Markdown Output Contract.

## Guardrails

- Preserve the template's node order.
- Do not include this prompt in the response.
