v21.4.12 of the TabularCsv plugin adds support for parsing one worksheet from an Excel workbook (*.xls, *.xlsx, and *.xlsm files are all supported).

Excel workbooks can contain more than one worksheet and the TabularCsv plugin must choose only one worksheet to parse. By default, the first worksheet in the workbook will be parsed. The [[Configuration]] object (the "top-level" of your TOML file) has two configurable properties to override the default workbook.

- If the **SheetName** property is set, then the first worksheet that matches the name (case-insensitively) will be parsed.
- If the **SheetNumber** property is set to a positive number, then the n-th worksheet will be parsed.

These two properties have no effect when parsing a plain text file like a CSV.