# Example 1

The [StageDischargeReadings plugin](https://github.com/AquaticInformatics/stage-discharge-readings-field-data-plugin) has been around for a while now, but its fixed CSV format does not support setting the reading grade, qualifiers, or reference point properties on the imported readings.

So let's create a Tabular plugin configuration which allows those extra properties to be set on imported readings.

(Scroll to the end of the page if you are impatient)

### Setting a grade on a reading

There are two grade-related properties available on [[Readings]]. Either the `GradeCode` or `GradeName` property can be configured to assign a numeric grade code or a text grade name from your data. If both properties are set, the `GradeName` will be used and the `GradeCode` will be ignored.

```toml
[Reading]
# ... other reading properties ...
# Pull the numeric grade code from the 'Grade' column
GradeCode = '@Grade' 
```

The grade assigned must exist in AQTS, or the entire visit will be rejected. If the grade codes or names in your CSV don't exactly match the AQTS grade configuration, consider using [[Aliases]] to transform your CSV grades into the correct shape.

### Setting some qualifiers on a reading

The `ReadingQualifiers` and `ReadingQualifierSeparators` properties tell the configuration how to extract qualifier names from your CSV data.

If you are only setting a single qualifier, then you only need to configure the `ReadingQualifiers` property.

```toml
Location = '@Location'
Time = '@Time'

[Reading]
Value = '@Temp'
ParameterId = 'TA'
UnitId = 'degC'
ReadingQualifiers = '@Qualifier'
```

The above configuration will parse a single qualifier from this CSV stream

```csv
Location, Time, Temp, Qualifier
LOC1, 2020-04-01T00:00:00Z, 12.5, Telemetry
LOC2, 1988-04-01T00:00:00Z, -2.5
```

That will assign the 'Telemetry' qualifier to the first reading, and no qualifers to the second reading.

If the source of the `ReadingQualifiers` can contain multiple qualifiers, then the CSV value must be delimited by some separator and you will need to specifiy the `ReadingQualifierSeparators` property, to tell the plugin how to split the extracted `ReadingQualifier` string value into multiple qualifier names.

The following example uses a semi-colon to separate multiple qualifiers

```toml
Location = '@Location'
Time = '@Time'

[Reading]
Value = '@Temp'
ParameterId = 'TA'
UnitId = 'degC'
ReadingQualifiers = '@Qualifiers'
ReadingQualifierSeparators = ';'
```

```csv
Location, Time, Temp, Qualifiers
LOC1, 2020-04-01T00:00:00Z, 12.5, Telemetry;Unverified
LOC2, 1988-04-01T00:00:00Z, -2.5
```

Like grades, any assigned qualifier names must exist in AQTS, so you may need to use [[Aliases]] to transform your qualifiers into the correct shape.

### Setting a reference point on a reading to enable datum conversion

The `ReferencePointName` and `UseLocationDatumAsReference` properties allow a length-based reading to perform datum conversion. Only one of the two properties should exist on any data row. Your configuration can specify both, and your CSV will then need to leave the appropriate columns blank as appropriate.

## The CSV we want to import

```csv
Location, Time, Parameter, Value, Unit, ReadingType, SubLocation, Comments, Grade, Qualifiers, ReferencePoint, UseLocalAssumedDatum
LOC1, 2020-04-01 8:15, TA, 12.5, degC, Routine, , Manual air temp reading, GOOD
LOC2, 2020-04-01 12:35, DepthToWater, 0.8, m, Routine, Pipe 1, Top of casing verification, FAIR, TIDAL;WET, MeasuringPoint
LOC3, 2020-04-01 23:42, DepthToWater, 0.5, m, Routine, Pipe 1, From ground surface, GOOD, , , true
```

## A configuration to parse readings with optional grades and qualifiers and reference point values

The TOML configuration which will import the three readings:

```toml
Location = '@Location'
Time = '@Time | DateTimeOnly | yyyy-MM-d H:m'

[Reading]
ParameterId = '@Parameter'
UnitId = '@Unit'
Value = '@Value'
ReadingType = '@ReadingType'
SubLocation = '@SubLocation'
Comment = '@Comments'
GradeName = '@Grade'
ReadingQualifiers = '@Qualifiers'
ReadingQualifierSeparators = ';'
ReferencePointName = '@ReferencePoint'
UseLocationDatumAsReference = '@UseLocalAssumedDatum'
```

