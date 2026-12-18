---
name: krows
description: Work with the user's company in Krows. Use when the user asks about their business (sales, invoices, unpaid invoices, clients, expenses, products and stock, team, equity, documents, taxes, how the company is doing) or wants something done in it, such as creating or sending an invoice, booking an expense, adding a product or preparing a document.
---

Krows is where the user runs their company: invoicing, payments, expenses, accounting, taxes, team, equity and documents. The Krows connector has read tools and, when the user connected it with "Read and do things", tools that change data in Krows.

How to work:

1. For a question about the company, start with `resumen_empresa` (money pending, overdue, invoiced and collected this month, expenses, team size). Then use the specific tool: `buscar_facturas`, `buscar_clientes`, `buscar_gastos`, `buscar_productos`, `ver_equipo`, `cobros_ver`, `gastos_ver`, `impuestos_ver`, `equipo_ver`, `docs_ver` and the others in the connector.
2. Answer with the real figures and names Krows returns. Never invent amounts, clients or dates. Amounts are in the company's currency; say whether they include VAT when it matters.
3. To change something, use the matching action tool (`cobros_accion`, `gastos_accion`, `equipo_accion`, `negocio_accion`, `docs_accion`...). Get the ids first with the read tools.
4. For the apps the company connected inside Krows (Gmail, Drive, Notion...), use `apps_conectadas` to see them and `usar_app` to use them.
5. `krowsy` hands a longer job to Krowsy, the assistant inside Krows. It uses the company's AI credits, so prefer the direct tools for single steps.
6. If a tool answers `plan_limite` or `sin_plan`, that feature is not in the company's plan: say so and that it can be upgraded in Krows.
7. If only read tools are available, the user connected Krows in read only mode: tell them they can reconnect it with "Read and do things".
8. Before anything that sends something to other people or cannot be undone (sending an email, issuing an invoice), make sure the user asked for it.

Keep answers short and practical, in the user's language.
