---
name: nama-web-apps
description: Build, change or fix a Nama ERP Web App or the HTML widget of a dashboard — a custom page, screen, portal, mobile page or kiosk ("تطبيق ويب", "صفحة مخصصة") in HTML, CSS and JavaScript that runs inside Nama with window.nama, plus its server endpoints in SQL and Groovy. Also for any Groovy code (Web App endpoint or entity flow) that should use the `nama` server API to find, create, save or delete records, get prices, run SQL, or send emails and notifications. Routes to the full skill in namaerp-docs.
---

# Nama Web Apps

A Web App lives **inside the customer's Nama ERP**: its files are stored on the server, it opens with the logged-in
user's session (no API key), and it is delivered with the Nama MCP tools or the REST upload. It is not a local HTML page
or an artifact, unless the user explicitly asks for one.

Read `namaerp-docs/docs/public/skills/web-app-builder.md` first and follow it. It says which pages to load:

| Need | Read |
|---|---|
| The page side: `window.nama`, endpoints, deploying, HTML widgets | `namaerp-docs/docs/integration/custom-front-ends-web-apps.md` |
| The `nama` object in Groovy (endpoints and entity flows): find, edit, create, save with approvals, prices, SQL, email, notify, `fail` | `namaerp-docs/docs/integration/nama-server-api-for-groovy.md` |
| Six complete apps to copy from | `namaerp-docs/docs/integration/web-app-examples.md`, files in `namaerp-docs/docs/public/webapp-examples/` |

Start from the nearest example app instead of writing from scratch. For a Groovy entity flow that is not part of a Web
App, the `groovy-writer.md` skill still applies; use `nama` in it.

If the docs checkout has no `web-app-builder.md`, it is out of date: update it as the CLAUDE.md "Keep the knowledge base
fresh" section says, then read it.
