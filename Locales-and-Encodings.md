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

## `EncodingName` - How to interpret international text



