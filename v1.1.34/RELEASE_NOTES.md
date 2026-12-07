# MTC MoveMint v1.1.34

- Remittance Report and Remittance Summary use the loadsheet’s labeled Invoice Date. The working-day selection controls which folder MoveMint reads.
- Remittance Report verifies the date in the generated workbook and keeps the existing report if date validation fails.

Requires Windows, desktop Excel, and an approved MoveMint device. The launcher downloads its matching engine through the licensing service.

Verified the date handling in Excel with synthetic XLS files using both the Python source and the compiled engine.
