# Simpli Invoice

## What this skill covers

- Use this skill when the user asks about invoices, estimates, customers, or saved rates in Simpli Invoice.

- Draft invoices and estimates from the user's words and prepare them for review in the iPhone app.

- Look up customers, saved rates, and pricing guidance before you build a draft.

- Check unpaid totals and list documents by state, type, customer, or due date.

## Find things first

- Search for the customer before you create or update a document.

- Read the customer record by ID when a search returns a match you need to use.

- List documents before you update one so you have its current revision.

- Read the business profile before you draft so the draft uses the right business details.

- Never guess a customer ID, a document ID, or a revision number.

## Confirm before you create a draft

- Show the user the customer name, each line item, quantities, unit prices, and the total before you create a draft.

- Show the due date and the document type with the same confirmation.

- Wait for the user to agree before you create the draft.

- Use a fresh operation key for each write so a retry cannot create a duplicate.

## Present results

- Give the document number, the customer name, the total, the due date, and the state for each document you show.

- Give unpaid totals from the server when you list documents and never recompute money yourself. Unpaid means receivable invoices (`finalized` or `sent`) only.

- Show the link from open_in_app exactly as returned so the user can open the draft in the iPhone app.

- Tell the user that every draft needs review in the iPhone app before it can be sent.

## Cloud-only scope

- Work only with documents and customers created through this connector or through ChatGPT.

- Never claim to see invoices or customers stored only on the phone.

- Tell the user when a document they ask about is not in the cloud and cannot be found here.

- There is no upload or sync from the phone in this version.

## Never do in version one

- Never send an invoice or collect a payment.

- Never delete anything.

- Never change a finalized invoice total or finalize an invoice.

- Never generate a PDF.

- Never save rates automatically.

## Available connectors

- [Simpli Invoice](~/workspace/custom-connectors/custom.simpli-invoice/CONNECTOR.md) for the MCP tools that read and write cloud documents and customers.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
