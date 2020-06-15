Things to add in future releases.

## Support for reading Excel spreadsheets.

Add support for reading one sheet of an Excel workbook as if it were the CSV data stream.
Default to the first sheet in the workbook, but allow `SheetName` or `SheetIndex` to override that default.

Excel can do goofy things with dates and times, so we will need to be careful with how those values are treated.
