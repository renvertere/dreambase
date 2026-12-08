# Text-to-Image Schema Prompt

Convert the supplied image concept into `t2i_schema_template.md`.

## Output Requirements

1. Generate one complete, standalone, Obsidian-compatible Markdown document beginning with exactly one YAML document-properties block.
2. Preserve every property from the template, resolve all Templater expressions, and do not omit empty properties.
3. Include one top-level title followed by every template section in its original order.
4. Populate the Rendered Table and Structured Prompt from the supplied concept.
5. Do not wrap the document in an outer code fence or add commentary outside it.

## Guardrails

- Preserve the template's node order.
- Do not include this prompt in the response.
