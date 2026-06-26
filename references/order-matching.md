# Order Matching

Use this when connecting invoices to orders, costs, receivables, or payables.

## Matching Priorities

1. Exact order number or contract number.
2. Counterparty name and tax ID.
3. Invoice amount and tax amount.
4. Goods/service name and cost category.
5. Date proximity to order, shipment, receipt, or payment.
6. Manual finance confirmation.

## Output Invoice Flow

Customer order -> delivery or settlement -> invoice request -> output invoice -> receivable status update -> collection matching.

Recommended order invoice fields:

- output_invoice_status: not_needed | not_issued | partially_issued | issued | red_lettered
- output_invoice_amount
- output_tax_amount
- invoice_issue_date
- invoice_number
- tax_period

## Input Invoice Flow

Purchase/outsourcing/logistics payable -> supplier invoice received -> OCR/import -> finance review -> payable cost matching -> input VAT status.

Recommended payable invoice fields:

- input_invoice_status: not_received | received | verified | abnormal | red_lettered
- invoice_total_amount
- invoice_tax_amount
- verified_amount
- unmatched_amount

## Common Mismatch Flags

- duplicate_invoice
- missing_order
- counterparty_mismatch
- amount_mismatch
- tax_amount_mismatch
- category_mismatch
- invoice_date_out_of_range
- red_letter_without_original

## Automation Boundary

Auto-suggest matches, but do not auto-post tax records or change official invoice status without finance confirmation.
