# MTC MoveMint v1.1.36

- Remittance Report Maker and Remittance Summary now read single-day Invoice Date ranges from DMS Loading Sheets, including `From 12/03/2026 To 12/03/2026`.
- A missing or conflicting Invoice Date, or a range that spans multiple days, leaves existing reports in place.

Requires Windows, desktop Excel, and an approved MoveMint device. The launcher downloads its matching engine through the licensing service.

Validated with 74 unit tests, synthetic Excel workbooks, and a same-day date range regression against the compiled engine. The live office batch was outside this validation.
