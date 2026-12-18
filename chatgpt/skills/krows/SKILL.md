---
name: krows
description: Work with the user's company in Krows. Use when the user asks about their business (sales, invoices, unpaid invoices, clients, expenses, team, products, how the company is doing) or wants something done in it, such as creating or sending an invoice, chasing a payment, booking an expense, writing to a client or preparing taxes.
---

Krows is where the user runs their company: invoicing, payments, expenses, accounting, taxes, team and documents. The Krows connector gives you read tools and, if the user allowed it, Krowsy, the assistant inside Krows that can act on everything.

How to work:

1. For a question about the company, start with `resumen_empresa` (money pending, overdue, invoiced and collected this month, expenses, team size). Then use the specific search: `buscar_facturas`, `buscar_clientes`, `buscar_gastos`, `buscar_productos` or `ver_equipo`.
2. Answer with the real figures and names Krows returns. Never invent amounts, clients or dates. Amounts are in the company's currency; say whether they include VAT when it matters.
3. To do something (create or send an invoice, chase a payment, book an expense, write to a client or employee, prepare a tax form, use another app the company connected to Krows), call `krowsy` with a clear instruction in the user's words and the details you already know. Krowsy acts with the user's own permissions and replies with what it did.
4. If `krowsy` is not available, the user connected Krows in read only mode: tell them they can reconnect it with "Read and ask Krowsy to do things" to let you act.
5. Before anything that goes to other people or cannot be undone (sending, issuing an invoice, paying), make sure the user asked for it.

Keep answers short and practical, in the user's language.
