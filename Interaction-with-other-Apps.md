# ERPNext Germany

ERPNext Germany provides a DocType called **Business Trip**. A **Purchase Invoice** created from a **Business Trip** references the _Business Trip_ and _Employee_ in order to reimburse invoices advanced by the employee. If this is the case, a **SEPA Payment Order** created from the **Purchase Invoice** will be directed at the _Employee_, not at the _Supplier_.