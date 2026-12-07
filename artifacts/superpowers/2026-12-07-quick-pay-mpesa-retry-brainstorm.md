# Quick Pay M-Pesa: second Payment Request on a Sales Order

## Cause
ERPNext `PaymentRequest.validate_payment_request_amount` sums `outstanding_amount` of every
submitted PR on the SO (`get_existing_payment_request_amount`). A timed-out/rejected STK push
leaves its PR submitted with full outstanding, so a retry for the same amount exceeds the SO total.

## Signal per attempt
Each STK push is an `Mpesa Express Request` (reference = Payment Request), status
In Progress / Completed / Failed. PR cancel already refuses when a Payment Entry exists
(`check_if_payment_entry_exists`).

## Proposal (in create_mpesa_payment_request, before the new PR)
For each open PR on the SO (docstatus 1, outstanding > 0):
- any Express Request Completed -> refuse: "may already be paid", name PR + receipt
- any In Progress -> query Daraja (stkpushquery) once; paid -> refuse; still pending -> refuse "wait";
  failed/timeout -> cancel
- all Failed / none -> cancel PR (comment: superseded by Quick Pay retry)
Client: if the SO has a Paid PR, frappe.confirm "PR-x (KES y) already paid on <date>. Send another?"

## Acceptance
- Retry after failed STK creates a new PR, old one Cancelled
- Retry while a push is pending or paid is refused with a clear message, nothing cancelled
- Test in quick_pay tests with Express Request rows stubbed (no Daraja calls)
