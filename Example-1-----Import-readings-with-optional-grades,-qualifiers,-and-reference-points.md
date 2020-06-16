The [StageDischargeReadings plugin](https://github.com/AquaticInformatics/stage-discharge-readings-field-data-plugin) has been around for a while now, but its fixed CSV format does not support setting the reading grade, qualifiers, or reference point properties on the imported readings.

So let's create a configuration that allows those extra properties to be set on imported readings.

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

The `ReadingQualifiers` and `ReadingQualifierSeparators` properties tell the configuration how to extract

Like grades, any assigned qualifiers must exist in AQTS, so you may need to use [[Aliases]] to transform your qualifiers into the correct shape.

### Setting a reference point on a reading to enable datum conversion

The `ReferencePointName` and `UseLocationDatumAsReference` properties allow a length-based reading to perform datum conversion. Only one of the two properties should exist on any data row. Your configuration can specify both, and your CSV will then need to leave the appropriate columns blank.

Let's