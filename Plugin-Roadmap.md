Things to add in future releases.

## Support for reading Excel spreadsheets.

This has been added in v21.4.12 of the plugin. See [[Importing Excel files]] for details.

## Smarter mapping of ESRI UTC offsets

ESRI's popular Survey123 product will export timestamps with an ever-changing definition of a UTC offset.

Previous versions of Survey 123 exported the negative of a typical UTC offset, using +7 hours for Pacific Standard Time instead of UTC-07:00.

So that was "what time is it in UTC when your local time-zone is midnight".

Since Sept 2019, they have changed their still-non-standard definition by adding 12 hours. "What time is it in UTC when you local time-zone is noon."

That is an incredibly weird format, and they keep changing it. Gah!

## Somehow support automatically uploading Survey123 images as visit attachments

Survey123 supports collecting images as part of a field survey, and AQTS supports attaching images (or any file type) to a visit, so it would be wonderful to automatically attach any images captured in the field as part of a survey response.

Achieving this will require some technical stuntwork, since the CSVs exported from Survey123 don't contain enough information to link to the survey's images, but a custom integration may be possible.