# [ERPNext](https://github.com/frappe/erpnext)

ERPNext needs to be installed because it provides the **Bank Transaction** DocType.

You can reconcile **Bank Transactions** against **Payment Entry** and **Journal Entry**. These are deemed "paid" vouchers - the **Bank Transaction** is already booked and only needs to be allocated.

You can also reconcile against "unpaid" **Purchase Invoice** and **Sales Invoice**. In this case, the appropriate **Payment Entry** or **Journal Entry** will be created for you and allocated to the **Bank Transaction**.

# [ERPNext Germany](https://github.com/alyf-de/erpnext_germany)

ERPNext Germany provides a DocType called **Business Trip**. A **Purchase Invoice** created from a **Business Trip** references the _Business Trip_ and _Employee_ in order to reimburse invoices advanced by the employee. If this is the case, a **SEPA Payment Order** created from the **Purchase Invoice** will be directed at the _Employee_, not at the _Supplier_.

To enable this feature, the banking app adds a field _Employee Bank Account_ to the **Purchase Invoice** form.

# [Mint](https://github.com/The-Commit-Company/mint)

Mint features a dedicated UI for bank reconciliation. It has some features we're lacking (e.g. an "undo" button) and lacks some features we have (e.g. matching voucher number and bank transaction purpose). All **Bank Transactions** synced via EBICS or imported manually (CAMT, MT940) can just as well be reconciled via mint.

# [HRMS](https://github.com/frappe/hrms)

If HRMS is installed, you can reconcile **Bank Transactions** against unpaid **Expense Claims**.

# [Lending](https://github.com/frappe/lending)

If Lending is installed, you can – in theory – reconcile **Bank Transactions** against **Loan Repayment** and **Loan Disbursement**. Note that this features is, to our knowledge at the time, unused and untested. Let us know if you need this feature.