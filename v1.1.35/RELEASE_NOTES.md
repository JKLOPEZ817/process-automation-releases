# MTC MoveMint v1.1.35

- Tally Report shows stock balances in whole cases, pieces, or inner boxes using the SKU's configured SYSPRO units. When a balance cannot be converted exactly, the Orders sheet displays `Check UOM` and retains the source balance for review.
- Orders replaces the volume columns with hidden source fields for reconciliation. S.O. Value displays as a whole number and retains the exact backorder amount for calculations.

Requires Windows, desktop Excel, and an approved MoveMint device. The launcher downloads its matching engine through the licensing service. Refreshing Orders requires access to SYSPRO.

Verified the whole-unit display and in-place refresh in desktop Excel with synthetic records using both the Python source and the compiled engine.
