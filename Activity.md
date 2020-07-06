# Activity Details

The Activity definition derives from the [[Core]] definition, and includes all of the base class properties.

| 5 Properties | Required | Description |
|---|---|---|
| Comment<br/>MergeWithComment<br/>MergeWithComments | N | 3 inherited [[Core]] properties. |
| [`[Time]`](../Timestamp)<br/>[`[[Times]]`](../Timestamp) | N | A list of timestamp definitions, combined into a single moment in time. |

The `[Time]` and `[[Times]]` definitions will be used to combine into a single moment in time.

If no time definitions are specified, the start time of the visit will be used as the activity start time.

While a single `Time` definition can often be enough to contain describe a time, some CSV files will store the date in one column and the time in a another column. Using multiple `[[Times]]` sections to combine the time and date is the solution.

```csv
Location, Date, Time, Value
LOC1, 2020-Apr-2, 12:35, 12.5
```

```toml
Location = '@Location'

[[Times]]
ColumnHeader = 'Date'
Type = 'DateOnly'
Format = 'yyyy-MMM-d'

[[Times]]
ColumnHeader = 'Time'
Type = 'TimeOnly'
Format = 'H:m'

[Reading]
Value = '@Value'
ParameterId = 'TA'
UnitId = 'degC'
```
