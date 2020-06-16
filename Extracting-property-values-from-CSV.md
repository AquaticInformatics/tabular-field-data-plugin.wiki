Every string property parsed by the Tabular plugin needs to come from one of of four possible sources:

| Source | Description | Example |
|---|---|---|
| **ColumnHeader** | Use the CSV column with the matching name. <br/><br/> The `@` character at the start of the value indicates that this is a columm header. | `Value = '@Water Temp'` <br/><br/>Use the CSV column named `Water Temp` (case-insensitive). |
| **ColumnIndex** | Use the 1-based column index. <br/>Excel-style column names like "AB" are also supported.<br/><br/> The `@#` followed by an integer value indicates that this is a numeric column index. | `Value = '@#3'` <br/><br/> Use the 3rd column from the CSV file. <br/><br/> `Value = '@# AB'` <br/><br/> Use the 28th column from the CSV file.|
| **FixedValue** | This is a fixed value, specific to your configuration. The data does not appear in your CSV file. | `UnitId = 'degC'` <br/><br/>Always use Celcius temperature units. |
| **PrefaceRegex** | Use a .NET Regular Expression to capture a pattern from the preface area and use the captured value. <br/><br/> The regular expression starts and ends with a forward slash `/` to distinguish it from the other 3 sources.  | `Party = '/^Party: (?<value>.*)$/'` <br/><br/>|

Any of the sources can also be [aliased](./Aliases), to map extracted value into something required by AQUARIUS Time-Series.
