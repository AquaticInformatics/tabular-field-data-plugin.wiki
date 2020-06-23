# Timestamp Details

The Timestamp definition derives from the [Column](./Column) definition, and includes all of the base class properties.

| PropertyName | Required | Description |
|---|---|---|
| Formats | N | An array of date time format pattern strings. When empty, the plugin will attempt to parse the timestamp using the configurations's `LocaleName` property. This is usually the best choice, since it accepts the widest possible set of formats without allowing accidental month/day ambiguity.<br/><br/> Any .NET custom date and time [format specifier](https://docs.microsoft.com/en-us/dotnet/standard/base-types/custom-date-and-time-format-strings) is supported. |
| Type | N | Defaults to `DateTimeOnly`. Must be one of: <br/> - `DateOnly` <br/> - `TimeOnly` <br/> - `DateTimeOnly` <br/> - `DateTimeOffset` <br/> - `DateAndSurvey123Offset` |
| UtcOffset | N | A UTC offset in one of these forms: <br/> - `+H` <br/> - `-H` <br/> - `+H:mm` <br/> - `-H:mm` <br/><br/> When not set, the UTC offset of the location owning the visit will be used. |

Accurately parsing timestamps can be a tricky thing, and the Tabular plugin provides extremely fine control over how your date & time values are extracted from your CSV data.

## When would I use multiple `[[Times]]` column definitions instead of a single `Time` definition?

Use a single `Time` definition when your timestamp contains both date and time information in a single source. Hopefully this is the case for most data, since that means a simpler configuration (simpler is always better!).

But you will need to use multiple `[[Times]]` sections if your date and time information is split across multiple CSV columns.

If your CSV was shaped like this (notice the introduction of a comma separating the date from the time):

```csv
The Location, The Date, The Time, The Temperature
LOC1, 2020-Jun-12, 12:35, 20.5
LOC2, 1988-Feb-8, 15:10, -3.5
```

Then this TOML configuration would parse it:
```toml
Location = '@The Location'

[[Times]]
ColumnHeader = 'The Time'
Type = 'TimeOnly' # Pull the time from this column

[[Times]]
ColumnHeader = 'The Date'
Type = 'DateOnly' # Pull the date from this column

[Reading]
Value = '@The Temperature'
ParameterId = 'TA'
UnitId = 'degC'
```

This configuration would also work, using the "short form" for the first `Time` property, and a long form `[[Times]]` section for the 2nd property.
```toml
Location = '@The Location'
Time = '@The Time | TimeOnly' # Just pull the time from this column

[[Times]]
ColumnHeader = 'The Date'
Type = 'DateOnly' # Pull the date from this column

[Reading]
Value = '@The Temperature'
ParameterId = 'TA'
UnitId = 'degC'
```
## What does the default date-time parsing support?

By default, without specifying any properties aside from the source of time data (ie. usually the CSV column holding the date and time text), the plugin will assume that dates and times are in the same UTC offset as the location owning the field data, in the configuration's `LocaleName`.

The general pattern accepted is "_\<Date\>_ _\<Time\>_", where:
- _\<Date\>_ is a locale-specific date component.
- _\<Time\>_ is a locale-specific time component.
- Whitespace separates the _\<Date\>_ and _\<Time\>_ components.
- Either component is optional (and would be best paired with a `Type` of `DateOnly` or `TimeOnly`, of course).

This is usually what you want, but you can always override the default behaviour when your data doesn't match the default expectations.

If you use the default behaviour (ie. if no `Formats` are explicitly specified) and the configuration `LocaleName` is also at its default value of `en-US`, then the following date and time text will be parsed by the Tabular plugin:

| Text | Parsed timestamp | Notes |
|---|---|---|
| `2020-04-01 13:45:56.123` | `2020-04-01T13:45:56.1230000` | This examples shows millisecond accuracy. |
| `Apr/1/2020 1:45 pm` | `2020-04-01T13:45:00.0000000` | This example uses AP/PM designators in the time component. |
| `10/04/2020 18:45` | `2020-10-04T18:45:00.0000000` | This example uses a 24-hour clock. |
| `2020/05/31 3:25:36.7654321 AM` | `2020-05-31T03:25:36.7654321` | This example shows full 100 nanosecond accuracy. |
| `Monday june 22 2020 5:47` | `2020-06-22T00:00:00.0000000` | This example includes a day of the week and a full month name. |
| `1984-October-29` | `1984-10-29T00:00:00.0000000` | There is no time information here, so it defaults to midnight. Using a `Type` of `DateOnly` is recommended here. |
| `07:35` | `xxxx-xx-xxT07:35:00.0000000` | There is no date information here, so the current date is used. Assuming the AQTS app server's date as parsed date component will most certaintly be wrong, so using a `Type` of `TimeOnly` is required here. |
| `1978/Jul/29 12:00+09:30` | `1978-07-29T12:00:00.0000000+09:30` | This example includes an explicit UTC offset, and should be used with a `Type` of `DateTimeOffset`. |

As you can see, the default method already handles a wide variety of differences in formats, full month names, abbreviated months names, upper and lowercase names, and separators between date components.

If you set the configuration to a different `LocaleName` like `es-ES` for Spanish, then `Lunes Junio 22 2020 17:05` would be parsed correctly as `2020-06-22T17:05:00.0000000`.