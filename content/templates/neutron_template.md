---
id: <% tp.date.now("YYYYMMDDHHmm") %>
title: <% JSON.stringify(tp.file.title) %>
type: neutron
tags:
  - neutron
  - note
  - concept
source:
aliases: []
related:
created: <% tp.date.now("YYYY-MM-DD") %>
---
---
id: <% tp.date.now("YYYYMMDDHHmm") %>
title: <% JSON.stringify(tp.file.title) %>
type: neutron
tags:
  - neutron
  - note
  - concept
source:
aliases: []
related:
created: <% tp.date.now("YYYY-MM-DD") %>
---
# <% tp.file.title %>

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
