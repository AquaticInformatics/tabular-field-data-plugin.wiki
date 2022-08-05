# Reading Details

The Reading definition derives from the [[Activity]] definition, and includes all of the base class properties.

| 32 Properties | Required | Description |
|---|---|---|
| Comment<br/>MergeWithComment<br/>MergeWithComments<br/>Time<br/>Times<br>DateOnly - v20.3+<br>TimeOnly - v20.3+<br/>Disabled - v21.4.12+ | N | 8 inherited [[Activity]] properties. |
| Value | Y | Required, unless `AllowEmptyValues` is `'true'`. See [readings with empty values](#readings-with-empty-values) for details. |
| AdjustmentAmount - v21.3+ | N | If omitted, the imported reading's value will just be the `Value` property.<br/><br/>Staring with v21.3 of the plugin: If `AdjustmentAmount` property is set, the `Value` property becomes the reading's "observed value" and reading's value becomes the addition of the observed value and the adjustment amount. |
| ParameterId | Y | |
| UnitId | Y | |
| ReadingType | N | If set, must be one of these values: <br/> - `RoutineBefore` <br/> - `Routine` <br/> - `RoutineAfter` <br/> - `ResetBefore` <br/> - `ResetAfter` <br/> - `CleaningBefore` <br/> - `CleaningAfter` <br/> - `AfterCalibration` <br/> - `ReferencePrimary` <br/> - `Reference` <br/> - `ExtremeMin` <br/> - `ExtremeMax` |
| GradeCode | N | Either the `GradeCode` or `GradeName` property can be configured to assign a numeric grade code or a text grade name from your data. If both properties are set, the `GradeName` will be used and the `GradeCode` will be ignored. |
| GradeName | N | Either the `GradeCode` or `GradeName` property can be configured to assign a numeric grade code or a text grade name from your data. If both properties are set, the `GradeName` will be used and the `GradeCode` will be ignored. |
| Method | N | If set, must be one of the parameter-specific [[Method Code]] values shown in the **System Config** app's **Methods** tab. If blank/empty, the reading will be imported with the `DefaultNone` method code, which applies to all parameters.<br/><br/>This is the **Method Code** value, not the **Method Name** value. (ie. `HGENCODER`, not `Encoder`) |
| Publish | N | |
| ReferencePointName | N | If set, the named reference point must already be defined for this location, or the visit will not be imported.<br/><br/>Only one of the `ReferencePointName` or `UseLocationDatumAsReference` properties can be set for any reading. |
| SensorUniqueId | N | |
| SubLocation | N | |
| UseLocationDatumAsReference | N | Can be set to `true` if the reading is relative to the location's local assumed datum.<br/><br/>Only one of the `ReferencePointName` or `UseLocationDatumAsReference` properties can be set for any reading. |
| Uncertainty | N | |
| MeasurementDeviceManufacturer | N | |
| MeasurementDeviceModel | N | |
| MeasurementDeviceSerialNumber | N | |
| ReadingQualifiers | N | An item ID or name from the [configurable `Reading Qualifier Type` list](./Configurable-Picklists) in the System Config page. <br/><br/>**Note**: Reading qualifiers are a different list of values than the list of time-series qualifiers. |
| ReadingQualifierSeparators | N | If your `ReadingQualifiers` column can specify a list of  qualifiers, you will need to specify the characters used to separate items in the list. See the [readings with grades and qualifiers example](https://aquaticinformatics.github.io/tabular-field-data-plugin/test-drive/?example=ReadingsWithGrades) to see this feature in action. |
| MeasurementDetailsCut | N | |
| MeasurementDetailsHold | N | |
| MeasurementDetailsTapeCorrection | N | |
| MeasurementDetailsWaterLevel | N | |
| AllowEmptyValues | N | When set to the string `'true'`, create a reading with no value when both `ParameterId` and `UnitId` have values. |
| AllowNonDetects - v21.4.6+ | N | When set the the string `'true'`, allow a non-numeric value to create an empty reading, adding the non-numeric value as a reading comment.<br/><br/>This property can be inferred to be true if the `NonDetectPrefix` property is set. |
| NonDetectPrefix - v21.4.6+ | N | When not empty and when a non-numeric value is detected, the prefix will be added to reading comment line, followed by the text value. See [Readings with non-detects](#readings-with-non-detects) for more details. |

### Readings with empty values

The field data framework allows you to import a reading with no value, but only a parameter and unit. This edge case allows you to record "I tried to measure this parameter, but I couldn't for some reason". Maybe the device was broken, or perhaps the measured value was too low to be significant.

To support this scenario set the `AllowEmptyValues` property to the quoted string `'true'`.

```toml
[Reading]
ParameterId = 'TA'
UnitId = 'degC'
Value = '@Temperature'
AllowEmptyValues = 'true' # Create a temperature reading, even when the 'Temperature' column is empty
```

### Readings with non-detects

Many field visit reading CSVs will use a non-numeric text value to indicate that the parameter was measured, but the reading had no numeric value.

Common non-detect values might be `ND` or `NA` or sometimes a less-than or greater-than qualifier like `< 1.0` or `> 200`.

The default behaviour is to reject any non-numeric text as invalid, causing the entire row to be ignored.

With this temperature CSV:
```cav
Location, Time, Temp, Comment
LOC1, 2020-Apr-01 12:00, 12.5,
LOC1, 2021-Apr-01 12:00, > 60, Waay too hot!
```

And this `[Reading]` configuration:
```toml
Location = '@Location'
Time = '@Time'

[Reading]
Value = '@Temp'
Comment = '@Comment'
ParameterId = 'TA'
UnitId = 'degC'
```

Line 3 will generate an error:
```
ERROR: Ignoring invalid CSV row: Line 3 'Readings[1].Value.ColumnHeader='Temp'': '> 60' is an invalid number.
```

A `[Reading]` section can be configured to allow non-detect values in either of two ways:
- By setting `AllowNonDetects = 'true'`.
- By setting the `NonDetectPrefix` property to any non-empty string. This prefix will be copied to the reading comment before the non-numeric text value.

When a non-detect value is encountered, an empty reading will be created, storing the non-numeric text as the start of the reading comment.

```toml
Location = '@Location'
Time = '@Time'

[Reading]
Value = '@Temp'
Comment = '@Comment'
ParameterId = 'TA'
UnitId = 'degC'
AllowNonDetects = 'true'
```
The above configuration will cause Line 3 to create an empty reading with two-line comment of `> 60\nWaay too hot!`.

You could also just set the `NonDetectPrefix` property. That will be enough of a hint to enable non-detect support.
```toml
Location = '@Location'
Time = '@Time'

[Reading]
Value = '@Temp'
Comment = '@Comment'
ParameterId = 'TA'
UnitId = 'degC'
NonDetectPrefix = 'Non-detect value: '
```
The reading comment would be `Non-detect value: > 60\nWaay too hot!`.