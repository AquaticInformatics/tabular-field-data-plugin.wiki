Every string property parsed by the Tabular plugin needs to come from one of of four possible source types.

Each source type has a supported "short form" syntax, which allows you to set the source from a single string value. This is the recommended approach, but you are always able to use the [longer form](#long-form-vs-short-form-syntax) syntax.

| Source Type | Description | Example "Short form" syntax |
|---|---|---|
| **ColumnHeader** | Use the CSV column with the matching name. <br/><br/> The `@` character at the start of the value indicates that this string is a columm header. | `Value = '@Water Temp'` <br/><br/>Use the CSV column named `Water Temp` (case-insensitive). |
| **ColumnIndex** | Use the 1-based column index. <br/>Excel-style column names like "AB" are also supported.<br/><br/> The `@#` followed by an integer value indicates that this is a numeric column index. | `Value = '@#3'` <br/><br/> Use the 3rd column from the CSV file. <br/><br/> `Value = '@# AB'` <br/><br/> Use the 28th column from the CSV file.|
| **FixedValue** | This is a fixed value, specific to your configuration. The data does not appear in your CSV file. | `UnitId = 'degC'` <br/><br/>Always use Celcius temperature units. |
| **[[PrefaceRegex]]** | The value is the same for every data row, and occurs only once in the preface area (the lines which preceed the header and data areas.) <br/><br/> Use a .NET Regular Expression to capture a pattern from the preface area and use the captured value. <br/><br/> The regular expression starts and ends with a forward slash `/` to distinguish it from the other 3 sources.  | `Party = '/^Party: (?<value>.*)$/'` <br/><br/>|

Any of the sources can also be [aliased](./Aliases), to map extracted value into something required by AQUARIUS Time-Series.

### Which source type should I use?

The answer depends upon your data.

We expect **ColumnHeader** and **FixedValue** source types to be used much more frequently than the **ColumnIndex** or **[[PrefaceRegex]]** source types.

### Prefer using **ColumnHeader** over **ColumnIndex** when possible.

You should also try to use **ColumnHeader** instead of **ColumnIndex** sources when your CSV data includes a fixed header row, since your configuration will be more robust.

Some CSV files won't include a header row, so your only option will be to use **ColumIndex** sources. These configurations will just be a bit more brittle.

If your configuration says "I only care the three columns named "Location", "Time", and "Value", then it will work with any CSV that contains one of each of those columns, ignoring any other column.

```toml
Location = '@Location'
Time = '@Time'

[Reading]
Value = '@Value'
ParameterId = 'TA'
UnitId = 'degC'
```

That configuration will parse this CSV:
```csv
Location, Time, Value
LOC1, 2020-04-01T00:00:00Z, 12.5
LOC2, 1988-04-01T00:00:00Z, -2.5
```

And it will also correctly parse this CSV:
```csv
Value, Location, Time
12.5, LOC1, 2020-04-01T00:00:00Z
-2.5, LOC2, 1988-04-01T00:00:00Z
```

And it will also correctly parse this CSV, ignoring the unused columns.
```csv
ObjectID, Location, Favourite Beatle, Time, Value
12345678, LOC1, John, 2020-04-01T00:00:00Z, 12.5
abcdefgh, LOC2, Paul or maybe Ringo, 1988-04-01T00:00:00Z, -2.5
```
Compare that to a configuration requesting "parse column 1 as the location, column 2 as the time, and column 3 as the reading value"

```toml
# We need to explicitly tell the configuration to expect 1 header row
HeaderRowCount = 1
Location = '@#1'
Time = '@#2'

[Reading]
Value = '@#3'
ParameterId = 'TA'
UnitId = 'degC'
```

This configuration will parse only parse the first CSV, and will complain loudly when it encounters the 2nd or 3rd CSV format.

### Long form vs. short form syntax

Using the short form syntax is strongly recommended, since the entire source can be represented by a single string, with a few special characters. But you are always able to use the long form if necessary.

Compare this short file to parse the location from the "Location" column, and the time from the "Time" column in the CSV example above.

The previous configurations have been using the short form syntax to specify both **ColumnHeader** and **FixedValue** settings in 7 lines.

```toml
Location = '@Location' # Short form ColumnHeader
Time = '@Time'         # Short form ColumnHeader

[Reading]
Value = '@#3'          # Short form ColumnIndex
ParameterId = 'TA'     # Short form FixedValue
UnitId = 'degC'        # Short form FixedValue
```

The equivalent configuration in long form, takes 14 lines:

```toml
# Same behaviour, but many more lines to express the same thing
[Location]
ColumnHeader = 'Location' # Note there is no leading @ in the long form

[Time]
ColumnHeader = 'Time' # Again, no leading @ in the long form.

[Reading.Value]
ColumnIndex = 3 # The index is a numeric property, not a string. So no quotes nor leading @# characters here either.

[Reading.ParameterId]
FixedValue = 'TA' # The same string value as the short form

[Reading.UnitId]
FixedValue = 'degC' # The same string value as the short form
```

As your configurations get more complex, the short form syntax helps you keep the overall number of lines as small as practical.

### Repeating column headers are automatically made unique in v21.4.12+

CSV files can often be generated with the same header name repeated more than once.

Consider this variation of the air temperature example CSV:

```csv
Location, Time, Value
LOC1, 2020-04-01T00:00:00Z, 12.5
LOC2, 1988-04-01T00:00:00Z, -2.5
```

That CSV is parsed with this TOML:

```toml
Location = '@Location'
Time = '@Time'

[Reading]
Value = '@Value'
ParameterId = 'TA'
UnitId = 'degC'
```

What if two more columns were added, to represent wind speed and direction:

```csv
Location, Time, Value, Value, Value
LOC1, 2020-04-01T00:00:00Z, 12.5, 3.5, 187
LOC2, 1988-04-01T00:00:00Z, -2.5, 4.5, 24
```

Now we have three parameter value columns, all named `Value`. So how can a `Value = '@Value'` column selector work?

To resolve the ambiguity, v21.4.12 of the TabularCsv plugin added logic to automatically ensure column headers are unique. It does this by detecting duplicate column headers, and appending "#{index}" to each in sequence.

Essentially, the plugin sees the `Location, Time, Value, Value, Value` header row as `Location, Time, Value#1, Value#2, Value#3`.

This allows the following TOML to parse the new CSV:

```toml
Location = '@Location'
Time = '@Time'

[[Readings]]
Value = '@Value#1'
ParameterId = 'TA'
UnitId = 'degC'

[[Readings]]
Value = '@Value#2'
ParameterId = 'US'
UnitId = 'km/hr'

[[Readings]]
Value = '@Value#3'
ParameterId = 'UD'
UnitId = 'deg'
```
