Every string property parsed by the Tabular plugin needs to come from one of of four possible sources:

| Source | Description | Example |
|---|---|---|
| **ColumnHeader** | Use the CSV column with the matching name. <br/><br/> The `@` character at the start of the value indicates that this is a columm header. | `Value = '@Water Temp'` <br/><br/>Use the CSV column named `Water Temp` (case-insensitive). |
| **ColumnIndex** | Use the 1-based column index. <br/>Excel-style column names like "AB" are also supported.<br/><br/> The `@#` followed by an integer value indicates that this is a numeric column index. | `Value = '@#3'` <br/><br/> Use the 3rd column from the CSV file. <br/><br/> `Value = '@# AB'` <br/><br/> Use the 28th column from the CSV file.|
| **FixedValue** | This is a fixed value, specific to your configuration. The data does not appear in your CSV file. | `UnitId = 'degC'` <br/><br/>Always use Celcius temperature units. |
| **[[PrefaceRegex]]** | Use a .NET Regular Expression to capture a pattern from the preface area and use the captured value. <br/><br/> The regular expression starts and ends with a forward slash `/` to distinguish it from the other 3 sources.  | `Party = '/^Party: (?<value>.*)$/'` <br/><br/>|

Any of the sources can also be [aliased](./Aliases), to map extracted value into something required by AQUARIUS Time-Series.

### Which source type should I use?

The answer depends upon your data.

We expect **ColumnHeader** and **FixedValue** to be used much more frequently than the **ColumnIndex** or **[[PrefaceRegex]]** source types.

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

This configuration will parse only parse the first CSV, and will complain loudly when in encounters the 2nd or 3rd CSV format.