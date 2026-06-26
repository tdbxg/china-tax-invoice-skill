# Invoice Fields

Use these fields when modeling Chinese VAT invoice or e-invoice records in business software.

## Base Document

- invoice_direction: output | input
- invoice_type: special_vat | ordinary_vat | electronic_invoice | digital_e_invoice | toll | transport | other
- invoice_status: draft | imported | pending_review | verified | abnormal | red_lettered | voided
- invoice_code
- invoice_number
- digital_invoice_number
- issue_date
- seller_name
- seller_tax_id
- buyer_name
- buyer_tax_id
- goods_or_service_name
- specification_model
- unit
- quantity
- unit_price_excluding_tax
- amount_excluding_tax
- tax_rate
- tax_amount
- total_amount_including_tax
- remarks
- source_file_id
- source_channel: manual | ocr | excel | api | email | platform

## Review Fields

- reviewed_by
- reviewed_at
- reviewed_amount_excluding_tax
- reviewed_tax_rate
- reviewed_tax_amount
- reviewed_total_amount
- review_note
- correction_reason

## China SME Useful Extensions

- linked_order_id
- linked_customer_id
- linked_supplier_id
- linked_payable_id
- linked_receivable_id
- cost_category: material | outsourcing | surface_treatment | packaging | logistics | equipment | service | other
- invoice_required: yes | no | unknown
- invoice_deadline
- tax_period
- deduction_status: not_applicable | pending | deducted | transferred_out | abnormal

## Validation Hints

- Check duplicate invoice identifiers within the same seller or buyer context.
- Check amount excluding tax + tax amount equals total amount within rounding tolerance.
- Check tax rate is allowed by company policy before posting.
- Check counterparty matches the order, payable, or receivable record.
- Check red-letter invoices link to original invoices when known.
