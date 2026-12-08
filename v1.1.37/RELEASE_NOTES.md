# MTC MoveMint v1.1.37

- New daily Picklist DMS Export folders include an empty `SO_PICKLIST_REPORT.xls`. Select it in the DMS export dialog and confirm Replace. Credit Memo and Tally skip the empty file.
- **10. Planning - Global** uses the chosen day's SO Pick List Report to build `GLOBAL MMDD.xls` in the Planning month folder. The workbook keeps the formatted DMS report and adds `Sheet3` with the sales order numbers, their original blank-row spacing, and comma-suffixed formulas. MoveMint asks before replacing a populated Global workbook.

Requires Windows, desktop Excel, and an approved MoveMint device. The launcher downloads its matching engine through the licensing service.

Validated with 78 unit tests, 7 desktop Excel integration tests, and a comparison with the reference Global workbook covering 1,107 sales orders.
