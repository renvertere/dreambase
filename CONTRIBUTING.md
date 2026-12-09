---
title: Contributing to DreamBase
type: guide
tags:
  - contributing
  - templates
updated: 2026-12-08
---

# 🤝 Contributing to DreamBase

Thanks for your interest in contributing to **Dreambase**!
This project is designed to provide **standardized Obsidian templates + prompts** for consistent, automation-friendly note-taking and learning.

To keep Dreambase clean and useful, please follow these guidelines when contributing.

## 📝 How to Contribute

1. **Check existing templates**
    - Browse `content/templates/` and `content/prompts/`.
    - Make sure your idea isn’t already covered.

2. **Open a Template Request**
    - Use the Template Request issue form.
    - Clearly state the purpose, structure, and output requirements.
    - Include whether an accompanying `.prompt.md` is needed.

3. **Wait for review/discussion**

    - We’ll refine the idea together.
    - This ensures every template aligns with Dreambase’s philosophy: **atomic, structured, prompt-driven**.

4. **Submit a Pull Request (PR)**

    - Add your new template to `content/templates/`.
    - If applicable, add its prompt to `content/prompts/`.
    - Update the main `README.md` to include your new template.
    - Follow existing naming conventions:
        - Templates: `*_template.md`
        - Prompts: `*.prompt.md`
    - Register the exact Template, Prompt, and TLCR paths in `resources/registry.yaml`.
    - Keep the canonical prompt and template content synchronized with the combined TLCR entry.


---

## 📐 Design Principles

- **Atomic** → Each template should capture one clear workflow or note type.
- **Strict Sections** → Use clearly defined headings. Always include placeholders if content is missing.
- **Prompt-Driven** → Every template should have (or be compatible with) an accompanying prompt.
- **Consistency** → Use the same markdown style across all templates.
- **Automation-Ready** → Avoid loose formatting. Notes must be LLM-parseable and Git-friendly.
- **Complete Documents** → Prompt-backed responses must include document properties and the entire note as literal source inside one outer `markdown` fence.
- **Obsidian-Only Repository** → Do not add standalone scripts, application code, build tooling, or runtime dependencies. The documented `makeobsvault` user helper is intentionally retained in `README.md`.


---

## ⚙️ Development Workflow

- Fork the repository.
- Create a feature branch (`feature/new-template-name`).
- Add your template + prompt.
- Add or update the matching TLCR entry when a prompt exists.
- Update `resources/registry.yaml`, `README.md`, and the template/TLCR indexes.
- Verify that every registered path exists and that TLCR content exactly matches its canonical prompt and template.
- Submit a PR with a clear description.


---

## 🛡️ Code of Conduct

By contributing, you agree to uphold a respectful and constructive environment.
Be kind, stay on topic, and focus on building a consistent, high-quality library of templates.

---

## 📜 License

All contributions to Dreambase are licensed under the **MIT License**.
By submitting a PR, you agree your work will be distributed under the same license.
