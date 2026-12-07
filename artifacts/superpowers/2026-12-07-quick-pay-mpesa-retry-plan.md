# Plan: Quick Pay M-Pesa retry clears dead Payment Requests

Branch: fix/quick-pay-mpesa-retry (cecypo_powerpack)

## 1. Tests first (cecypo_powerpack/quick_pay/test_api.py)
Submitted SO + submitted PR (Phone channel, gateway stubbed) + Mpesa Express Request rows
inserted directly (no Daraja). check_transaction_status patched.
- all pushes Failed -> new request created, old PR Cancelled
- a push Completed -> refused "may already be paid", old PR untouched
- a push In Progress, query leaves it In Progress -> refused "still waiting", untouched
- a push In Progress, query marks it Failed -> old PR cancelled, new one created
- PR with no pushes at all -> cancelled
Verify: bench --site test.localhost run-tests --module cecypo_powerpack.quick_pay.test_api  (red)

## 2. Server (quick_pay/api.py)
`_clear_dead_mpesa_requests(so)` called in create_mpesa_payment_request before the new PR:
- open PRs: reference SO, docstatus 1, outstanding_amount > 0
- per PR, its Mpesa Express Requests; In Progress ones -> check_transaction_status(name)
  (lazy import from frappe_mpsa_payments; it sets Completed/Failed itself) then re-read status
- any Completed -> frappe.throw naming PR (+ transaction_id) "may already be paid; reload the order"
- any still In Progress -> frappe.throw "customer has not answered PR-x yet; try again in a minute"
- else pr.cancel() (ignore_permissions) + comment "Cancelled by Quick Pay retry: STK push failed"
Verify: tests green.

## 3. Client (public/js/quick_pay_mpesa.js)
Before Send Request: if the SO has a Paid PR (frappe.db.get_list via existing endpoint or a
small whitelisted helper), frappe.confirm "PR-x (KES y) was already paid on <date>. Send another?"
Server-side refusal messages surface through the existing error handler.
Verify: bench build --app cecypo_powerpack; browser check on dev with a failed PR.

## 4. Review + land
superpowers review, merge to main, push upstream/main.
