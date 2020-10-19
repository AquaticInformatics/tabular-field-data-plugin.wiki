Configurations have two configurable properties which tell the TabularCSV plugin how to interpret the CSV data.

The default values of `en-US` and `UTF-8` are fine for many use cases, but some external systems may generate CSV data with different assumptions. Changing the `LocaleName` or `EncodingName` properties can help guide the plugin to understand the data better.

## `LocaleName` - How to intepret dates, times, and numbers

The `LocaleName` property will default to `en-US` if omitted, and tells the Tabular plugin how to interpret locale-specific text like:
- Month names (full names like 'March' and abbreviated names like 'Mar')
- Day names (full names 'Monday' and abbreviated names like 'Mon')
- Default day/month ordering (ie. is `4/1/2010` the first of April or the 4th of January?)
- AM/PM designators
- Numeric decimal separator. (is it period like `3.14` in English, or a comma like `3,14` in French?)
- How to perform case-insensitive sorting of text

### What are valid `LocaleName` values?

Locale names are the names supported by the .NET framework. There are hundreds of supported locales, so the locale you need is probably in there somewhere.

The `Language tag` column of [this table](https://docs.microsoft.com/en-us/openspecs/windows_protocols/ms-lcid/a9eac961-e77d-41a6-90a5-ce1a8b0cdb9c) lists the currently supported .NET locale names.

Locales can be *neutral* like `LocaleName = 'es'` for all Spanish languages, or *regional* like `LocaleName = 'es-ES'` for Spain and `LocaleName = 'es-MX'` for Mexico.

## `EncodingName` - How to interpret international text and get rid of those weird � thingys

Version 20.3+ of the TabularCSV plugin adds support for the `EncodingName` configuration property.

The `EncodingName` property defaults to `utf-8` and tells the plugin how to convert the bytes of CSV data into text.

Different encodings will treat text characters differently. For example, the temperature degree symbol `°` is encoded as two bytes in UTF-8 (`\xC2` and `\xB0`), but only takes a single byte (`\xB0`) in ANSI encodings.

If you are seeing black diamond question mark � characters when preloading your CSV data in the [Test Drive page](https://aquaticinformatics.github.io/tabular-field-data-plugin/test-drive), then your CSV data is not UTF-8 compliant, and you'll need to tell the plugin which encoding to use by setting the `EncodingName` property.

After UTF-8, the ANSI encoding is most likely, which is formally named `Windows-1252`.

```toml
EncodingName = 'Windows-1252' # Select the ANSI code page
```

The encoding name is case-insensitive, and you can also just specify the code page number inside the string.

So `EncodingName = 'Windows-1252'` and `EncodingName = 'windows-1252'` and `EncodingName = '-1252'` are all equivalent ways to specify the ANSI code page encoding.

A full list of .NET encoding names and code pages can be found on [this page](https://docs.microsoft.com/en-us/dotnet/api/system.text.encoding.getencodings?view=netcore-3.1).
