---
name: china-tax-invoice
description: China tax and invoice workflow guidance for business software. Use when designing, reviewing, or implementing Chinese VAT invoice, e-invoice, fapiao OCR, invoice verification, output/input VAT, order-to-invoice matching, accounts receivable/payable invoice status, or China-localized finance/tax modules for ERP, factory, trading, or SME systems.
---

# China Tax Invoice

## Core Rule

Treat tax rules as high-stakes and time-sensitive. For current legal rates, filing rules, official API availability, or compliance decisions, verify against official tax bureau sources or the user's tax advisor before finalizing.

This skill helps model software workflows and data structures. It does not provide legal, tax, or accounting advice.

## Workflow

1. Identify the business flow: sales invoice, purchase invoice, expense invoice, bank receipt, red-letter invoice, invoice verification, or tax report.
2. Determine whether the data is for operational tracking, financial posting, or tax compliance.
3. Use the relevant reference:
   - Invoice fields: read `references/invoice-fields.md`.
   - Order/invoice matching: read `references/order-matching.md`.
   - Compliance boundaries and validation: read `references/compliance-boundaries.md`.
4. Design both the source document record and the confirmed accounting/tax record. Keep OCR/raw import data separate from reviewed data.
5. Include review status, operator, timestamp, and correction trail for finance auditability.

## Practical Defaults

For a China SME order-finance system, model these first:

- Output invoices for customer orders.
- Input invoices for materials, outsourcing, logistics, packaging, equipment, and services.
- Invoice status on each order: not required, to issue, issued, partially issued, received, verified, abnormal, red-lettered.
- Amount fields: amount excluding tax, tax rate, tax amount, total amount including tax.
- Matching dimensions: order number, customer/supplier, invoice number, goods/service name, date, amount, and tax amount.

## Implementation Guidance

- Never overwrite OCR/imported fields during manual review. Store reviewed fields separately.
- Require human confirmation before using OCR output to update invoice status, payable status, cost, or VAT reports.
- Flag mismatches instead of auto-correcting them: amount mismatch, counterparty mismatch, duplicate invoice number, invalid tax rate, missing order, wrong invoice direction.
- Keep invoice files or images linked to records but do not expose them publicly.
- In public demos, use simulated invoice numbers and fake company names only.

## When Building UI

Prefer dense finance-oriented screens:

- Invoice list with filters for status, counterparty, date, tax rate, and unmatched records.
- Detail panel showing original OCR/import fields next to reviewed fields.
- Batch import for Excel/CSV invoice ledgers.
- Matching queue for invoices that need order or payable/receivable reconciliation.
- Dashboard cards for pending output invoices, unverified input invoices, duplicate risks, and unmatched tax amounts.

## Data Safety

Invoice images, tax numbers, bank details, customer/supplier data, and invoice verification results are sensitive business data. Do not upload or transmit them to third-party services unless the user has explicitly approved that destination and data type.
