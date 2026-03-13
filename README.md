# ca-automation-tools
Automation tools for CA practice including tax and financial data processing.

## Bank statement parser (HTML)
Open `bank_statement_parser.html` in a browser and paste the raw text from an Indian bank statement, or drag-and-drop/upload a `.txt`/`.csv` statement file.
The tool extracts transactions into CSV with columns:

- Date
- Description
- Debit
- Credit
- Balance

It also attempts to extract opening and closing balances.
