## MTC MoveMint v1.1.30

- **Tally Report** timestamps warehouse inventory checks. Stock codes show blue when Stock Free and Available disagree, and gray when figures are unverified or come from a previous snapshot. Tally also updates numeric totals and warns when a Ready To Print export covers only part of the refreshed order list.
- **DOC-PRINT** uses the exact folder selected by Pick List in sequences such as `2,3,4`, even when Credit Memo reads an older export. It checks for duplicate vehicles and Sales Orders before writing, preserves the order of the TXT lines, and recalculates journal counts and totals from the checked Pick List data. A failed save rolls back earlier file replacements in the batch.
- Download `MTC_MoveMint.exe` for manual installation. `PROCESS_AUTOMATION.exe` is the compatibility asset for existing update clients.

Verified with 66 unit tests, Excel on synthetic `.xls` and `.xlsx` exports, a locked-journal retry, and an offline Windows startup check. Live DMS and SYSPRO validation is pending.
