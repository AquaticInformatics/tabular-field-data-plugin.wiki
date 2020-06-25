"[All problems in computer science can be solved by another level of indirection.](https://en.wikipedia.org/wiki/Indirection#:~:text=A%20famous%20aphorism%20of%20David,for%20%22level%20of%20indirection%22.)"

Aliases represent a powerful mechanism for mapping values extracted from the CSV into different values required by AQTS.

Any data extracted from the CSV file can be run through an alias mapping. If a match is found, the alias will be used instead of the CSV value, otherwise the original CSV value will be used.

One common example is unit ID or parameter ID mapping.

What if you had a CSV of temperature data like this:

```csv
Location, Time, Value, Unit
Loc1, 2020-Apr-1, 0, °C
Loc2, 2020-Apr-1, 32, °F
```

The appropriate AQTS unit IDs are `degC` and `degF`, so you'll need to alias the Units column. This config will do the trick:

```toml
[Location]
ColumnHeader = 'Location'

[Time]
ColumnHeader = 'Time'
Format = 'yyyy-MMM-d'
Type = 'DateTimeOnly'

[Reading]
Value = '@Value'
ParameterId = 'TA'

[Reading.UnitId]
ColumnHeader = 'Unit'
Alias = 'Units'

[Aliases.Units]
'°C' = 'degC'
'°F' = 'degF'
```

Using the string short form syntax, the configuration can be made even more concise:
```toml
# Append the {aliasName} pattern to the end of a short form string
Location = '@Location{Locations}'
Time = '@Time'

[Reading]
Value = '@Value'
ParameterId = 'TA'
UnitId = '@Unit{Units}' 

[Aliases.Units]
'°C' = 'degC'
'°F' = 'degF'

[Aliases.Locations]
'Loc1' = 'LOCATION1'
'Loc2' = 'GWX0005J'
```

