Configurations have two configurable properties which tell the TabularCSV plugin how to interpret the CSV data.

The default values of `en-US` and `UTF-8` are fine for many use cases, but some external systems may generate CSV data with different assumptions. Changing the `LocaleName` or `EncodingName` properties can help guide the plugin to understand the data better.

# `LocaleName` - How to intepret dates, times, and numbers

The `LocaleName` property will default to `en-US` if omitted, and tells the Tabular plugin how to interpret locale-specific text like:
- Month names (full names like 'March' and abbreviated names like 'Mar')
- Day names (full names 'Monday' and abbreviated names like 'Mon')
- Default day/month ordering (ie. is `4/1/2010` the first of April or the 4th of January?)
- AM/PM designators
- Numeric decimal separator. (is it period like `3.14` in English, or a comma like `3,14` in French?)

# `EncodingName` - How to interpret 