v21.4.12 of the TabularCsv plugin adds support for a **Disabled** property on nearly every activity type, with a default value of `'false'`.

Most other activities which can be imported have at least pmerequired field which must be parsed from your CSV file. If the column is blank or empty, then the activity is not imported.

Eg. To import a [Reading](./Readings) you need to set the `Value` property. If `Value` is not set, all the other 31 properties will be ignored.

The purpose of the **Disabled** property is to allow an activity to not be imported even when its required properties are set. This allows some clever TOML configurations to apply some conditional logic, typically through an [Alias](./Aliases) of some type.

The essential logic for importing any field data activity into AQTS becomes:
- If the **Disabled** property is `'true'`, then skip the activity.
- Else if any of the required properties are not set, then skip the activity.
- Else import the activity.

## Importing different discharge activity types based on a column

There are 5 different discharge channel measurement activities. Your CSV file might have a column which specifies which of the 5 channel measurements was performed.

```csv
Location, Time, Type, Discharge, Area, Width, Velocity
LOC1, 2022-Apr-01 12:30, ADCP, 100.5, 57, 33, 7.5
LOC2, 2022-May-01 12:30, Other, 10.5, 5, 3, 0.75
```

This TOML configuration will use the `Type` column and some aliases, to conditionally enable different activity types.

For ADCP measurments, the `[AdcpDischarge]` section will only be enabled when the `Type` column is `ADCP`, since the `{OnlyAdcp}` alias will map the `ADCP` text (case-insensitive) to a blank value (keeping the Disabled property at its default `'false'` value. Any other value will be mapped by the OnlyAdcp alias to `'true'` and no ADCP activity will be imported for the data row.

This pattern is applied to all 5 discharge measurement types to enable some conditional logic.

```toml
Location = '@Location'
Time = '@Time'

[AdcpDischarge]
Disabled = '@Type{OnlyAdcp}'
TotalDischarge = '@Discharge'
AreaValue = '@Area'
WidthValue = '@Width'
MeanIndexVelocity = '@Velocity'
DischargeUnitId = 'm^3/s'
DistanceUnitId = 'm'
AreaUnitId = 'm^2'
VelocityUnitId = 'm/s'

[PanelDischargeSummary]
Disabled = '@Type{OnlyPanel}'
TotalDischarge = '@Discharge'
AreaValue = '@Area'
WidthValue = '@Width'
MeanIndexVelocity = '@Velocity'
DischargeUnitId = 'm^3/s'
DistanceUnitId = 'm'
AreaUnitId = 'm^2'
VelocityUnitId = 'm/s'

[OtherDischarge]
Disabled = '@Type{OnlyOther}'
TotalDischarge = '@Discharge'
AreaValue = '@Area'
WidthValue = '@Width'
MeanIndexVelocity = '@Velocity'
DischargeUnitId = 'm^3/s'
DistanceUnitId = 'm'
AreaUnitId = 'm^2'
VelocityUnitId = 'm/s'

[VolumetricDischarge]
Disabled = '@Type{OnlyVolumetric}'
TotalDischarge = '@Discharge'
AreaValue = '@Area'
WidthValue = '@Width'
MeanIndexVelocity = '@Velocity'
DischargeUnitId = 'm^3/s'
DistanceUnitId = 'm'
AreaUnitId = 'm^2'
VelocityUnitId = 'm/s'

[EngineeredStructureDischarge]
Disabled = '@Type{OnlyFlume}'
TotalDischarge = '@Discharge'
AreaValue = '@Area'
WidthValue = '@Width'
MeanIndexVelocity = '@Velocity'
DischargeUnitId = 'm^3/s'
DistanceUnitId = 'm'
AreaUnitId = 'm^2'
VelocityUnitId = 'm/s'

[Aliases.OnlyAdcp]
'Adcp' = ''
'' = 'true'

[Aliases.OnlyPanel]
'Panel' = ''
'' = 'true'

[Aliases.OnlyOther]
'Other' = ''
'' = 'true'

[Aliases.OnlyVolumetric]
'Volumetric' = ''
'' = 'true'

[Aliases.OnlyFlume]
'Flume' = ''
'' = 'true'
```
