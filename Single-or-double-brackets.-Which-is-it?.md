## Do I use `[single]` or `[[double]]` brackets for section names?

You should keep things simple and use `[single]` brackets for a section name, when possible.

There are a few sections which can occur multiple times in an object. Those sections will typically match both a `[SingularName]` section in single square brackets and multiple `[[PluralNames]]` sections in double square brackets.

If you are only parsing one of the items per row, you can choose either the singlular or plural form syntax.
If you are parsing multiple items per row, you will need to use the plural double bracket form.

This approach tends to make the simpler configurations a bit more readable.

Assume you are parsing these Celcius air temperature readings

```csv
Location, Time, Air
LOC1, 2020-04-01T00:00:00Z, 12.5
LOC2, 1988-04-01T00:00:00Z, -2.5
```

This configuration with the `[singular]` form would work:
```toml
Location = '@Location'
Time = '@Time'

[Reading]
Value = '@Air'
ParameterId = 'TA'
UnitId = 'degC'
```

And so would this configuration using the `[[plural]]` syntax:

```toml
Location = '@Location'
Time = '@Time'

[[Readings]]
Value = '@Air'
ParameterId = 'TA'
UnitId = 'degC'
```

You are free to use either form, and Tabular plugin will tend to do the right thing.

### Let's add 2nd reading column

We'll add a water temperature reading column to the CSV:

```csv
Location, Time, Air, Water
LOC1, 2020-04-01T00:00:00Z, 12.5, 5.6
LOC2, 1988-04-01T00:00:00Z, -2.5, 0.2
```

Either of these configuations will work:

A mix of `[singular]` and `[[plural]]` sections:
```toml
Location = '@Location'
Time = '@Time'

# Match the first reading using the [singular] form
[Reading]
Value = '@Air'
ParameterId = 'TA'
UnitId = 'degC'

# Match the second reading using the [[plural]] form
[[Readings]]
Value = '@Water'
ParameterId = 'TW'
UnitId = 'degC'
```
Or just use two `[[plural]]` sections:
```toml
Location = '@Location'
Time = '@Time'

[[Readings]]
Value = '@Air'
ParameterId = 'TA'
UnitId = 'degC'

[[Readings]]
Value = '@Water'
ParameterId = 'TW'
UnitId = 'degC'
```

## Where are these `[singular]` and `[[plural]]` properties used?

Most of the configuration sections have some form of these.

- `[Time]` and `[[Times]]` for all [[Activity]] classes (which is most things).
- `[StartTime]` and `[[StartTimes]]`, and `[EndTime]` and `[[EndTimes]]` for all [[TimeRangeActivity]] classes
- `[Comment]`, `[MergeWithComment]`, and `[[MergeWithComments]]` for [[Core]] classes (again, nearly everything)

You'll also see collections of other items in the [[Configuration]] object
- `[Reading]` and `[[Readings]]`
- `[Calibration]` and `[[Calibrations]]`
- `[Inspection]` and `[[Inspections]]`
- `[LevelSurvey]` and `[[LevelSurveys]]`
- `[AdcpDischarge]` and `[[AdcpDischarges]]`
- `[PanelDischargeSummary]` and `[[PanelDischargeSummaries]]`
