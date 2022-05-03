"[All problems in computer science can be solved by another level of indirection.](https://en.wikipedia.org/wiki/Indirection#:~:text=A%20famous%20aphorism%20of%20David,for%20%22level%20of%20indirection%22.)"

Aliases represent a powerful mechanism for mapping values extracted from the CSV into different values required by AQTS.

Any data extracted from the CSV file can be run through an alias mapping. If a match is found (case-insensitive), the alias will be used instead of the CSV value, otherwise the original CSV value will be used.

Aliases are typically defined in two places in your configuration:
- Named with the column definition for the property being aliased, typically with a name in curly brackets.
- As an `[Aliases.Name]` section at the bottom of the TOML configuration. This section has as many alias definitions as needed.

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

## Each alias is a set of key/value pairs

Each line in the alias definition is a '_key_' = '_value_' pair.

In the above `[Aliases.Unit]` definition, the keys are °C and °F.

## An empty key acts like an else/otherwise clause

Starting with plugin v21.4.6, and empty key will act as an else/otherwise/catch-all mapping, allowing your alias to pick one value to which all other candidate keys will be mapped. Before v21.4.6, and empty key would never have any effect, since that part of the alias map is never techincally possible to reference.

Empty key mapping is helpful when you need to wrangle your data into a small selection of possible values. Let's say you need to import some discharge measurements and you want to import a Qualitative Uncertainty value from a CSV column.

AQTS only supports 5 possible values: Excellent, Good, Fair, Poor, and Unspecified. No other values are supported. An empty alias key can help you map free form text in a predictable way, without needing to worry about weird outliers.

```toml
[OtherDischarge]
QualitativeUncertainty = '@FreeFormTextColumn{Quality}'

[Aliases.Quality]
'' = 'Unspecified' # map all other values to Unspecified
'Excellent' = 'Excellent'
'Perfect' = 'Excellent'
'Good' = 'Good'
'OK' = 'Good'
'Pretty good' = 'Fair'
'Fair' = 'Fair'
'Poor' = 'Poor'
'Bad' = 'Poor'
'Yucko' = 'Poor'
```

The addition of the empty key above will map any other text value to an unspecified uncertainty.

