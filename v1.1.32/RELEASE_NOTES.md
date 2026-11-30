## MTC MoveMint v1.1.32

- After generating a **Requested Ship Date** Tally Report, open it in desktop Excel and press **R** in MoveMint. MoveMint refreshes and saves the same workbook while it stays open. Save any edits in Excel before refreshing.
- The **Requested Ship Date** and **DMS export folder date** prompts accept single-digit months and days. For example, both 2026-12-5 and 2026-12-05 work. Invalid dates and reversed ranges have separate messages.
- Download **MTC_MoveMint.exe** for manual installation. **PROCESS_AUTOMATION.exe** is the compatibility asset for existing update clients.

Verified with 68 unit tests and desktop Excel 16.0 using synthetic reports. Tests covered repeated refreshes, stock colors, vehicle formulas, and recovery after a simulated failure. Live SYSPRO and signed auto-update validation are pending.
