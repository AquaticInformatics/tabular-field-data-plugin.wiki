Things to add in future releases.

## Support for reading Excel spreadsheets.

Add support for reading one sheet of an Excel workbook as if it were the CSV data stream.
Default to the first sheet in the workbook, but allow `Configuration.SheetName` or `Configuration.SheetIndex` to override that default.

Excel can do goofy things with dates and times, so we will need to be careful with how those values are treated.

## Support different locales

Add a `Configuration.Culture` property. Default to the .NET Invariant culture, which is `en-US`.

This will enable parsing of floating point numbers with a comma sepatator like `3,14` in French or Spanish locales.

## Smarter mapping of ESRI UTC offsets

ESRI's popular Survey123 product will export timestamps with an ever-changing definition of a UTC offset.

Previous versions of Survey 123 exported the negative of a typical UTC offset, using +7 hours for Pacific Standard Time instead of UTC-07:00.

So that was "what time is it in UTC when your local time-zone is midnight".

Since Sept 2019, they have changed their still-non-standard definition by adding 12 hours. "What time is it in UTC when you local time-zone is noon."

That is an incredibly weird format, and they keep changing it. Gah!