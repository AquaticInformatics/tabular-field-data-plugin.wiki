Things to add in future releases.

## Support for reading Excel spreadsheets.

Add support for reading one sheet of an Excel workbook as if it were the CSV data stream.
Default to the first sheet in the workbook, but allow `Configuration.SheetName` or `Configuration.SheetIndex` to override that default.

Excel can do goofy things with dates and times, so we will need to be careful with how those values are treated.

## Smarter mapping of ESRI UTC offsets

ESRI's popular Survey123 product will export timestamps with an ever-changing definition of a UTC offset.

Previous versions of Survey 123 exported the negative of a typical UTC offset, using +7 hours for Pacific Standard Time instead of UTC-07:00.

So that was "what time is it in UTC when your local time-zone is midnight".

Since Sept 2019, they have changed their still-non-standard definition by adding 12 hours. "What time is it in UTC when you local time-zone is noon."

That is an incredibly weird format, and they keep changing it. Gah!

## Somehow support automatically uploading Survey123 images as visit attachments

Survey123 supports collecting images as part of a field survey, and AQTS supports attaching images (or any file type) to a visit, so it would be wonderful to automatically attach any images captured in the field as part of a survey response.

Achieving this will require some technical stuntwork, since the CSVs exported from Survey123 don't contain enough information to link to the survey's images, but a custom integration may be possible.