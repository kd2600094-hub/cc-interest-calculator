# CC Interest Calculator

A browser-based Cash Credit / Overdraft interest estimator with a royal violet and gold interface.

## Run locally
Open `index.html` in a modern browser. No build step or server is required.

## Statement format
Upload a CSV export with a header row containing a date column and either:
- a running/closing balance column; or
- debit and credit columns (for which balances are reconstructed from zero).

Supported common header variants include Date / Transaction Date, Debit / Withdrawal / DR, Credit / Deposit / CR, and Balance / Closing Balance / Running Balance. Dates such as YYYY-MM-DD and DD-MM-YYYY are supported.

## Important
This is an estimator, not a bank-certified statement parser. PDF and Excel files must first be exported to CSV. The file is processed locally in the browser and is not transmitted to a server. The calculation uses positive closing debit balances, selected day-count basis, and user-entered annual rate. Confirm bank-specific value-date and interest conventions before use.
