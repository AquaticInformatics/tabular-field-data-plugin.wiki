# Reading Details

The Reading definition derives from the [[Activity]] definition, and includes all of the base class properties.

| 27 Properties | Required | Description |
|---|---|---|
| Comment<br/>MergeWithComment<br/>MergeWithComments<br/>Time<br/>Times | N | 5 inherited [[Activity]] properties. |
| Value | N | |
| ParameterId | Y | |
| UnitId | Y | |
| ReadingType | N | If set, must be one of these values: <br/> - `RoutineBefore` <br/> - `Routine` <br/> - `RoutineAfter` <br/> - `ResetBefore` <br/> - `ResetAfter` <br/> - `CleaningBefore` <br/> - `CleaningAfter` <br/> - `AfterCalibration` <br/> - `ReferencePrimary` <br/> - `Reference` <br/> - `ExtremeMin` <br/> - `ExtremeMax` |
| GradeCode | N | |
| GradeName | N | |
| Method | N | |
| Publish | N | |
| ReferencePointName | N | |
| SensorUniqueId | N | |
| SubLocation | N | |
| UseLocationDatumAsReference | N | |
| Uncertainty | N | |
| MeasurementDeviceManufacturer | N | |
| MeasurementDeviceModel | N | |
| MeasurementDeviceSerialNumber | N | |
| ReadingQualifiers | N | An item ID or name from the configurable `Reading Qualifier Type` list in the System Config page. <br/><br/>**Note**: Reading qualifiers are a different list of values than the list of time-series qualifiers. |
| ReadingQualifierSeparators | N | |
| MeasurementDetailsCut | N | |
| MeasurementDetailsHold | N | |
| MeasurementDetailsTapeCorrection | N | |
| MeasurementDetailsWaterLevel | N | |

