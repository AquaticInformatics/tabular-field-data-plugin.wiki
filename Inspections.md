# Inspection Details

The Inspection definition derives from the [[Activity]] definition, and includes all of the base class properties.

| 13 Properties | Required | Description |
|---|---|---|
| Comment<br/>MergeWithComment<br/>MergeWithComments<br/>Time<br/>Times<br>DateOnly - v20.3+<br>TimeOnly - v20.3+<br/>Disabled - v21.4.12+ | N | 8 inherited [[Activity]] properties. |
| InspectionType | Y | Must be one of: <br/> - `BubbleGage` <br/> - `CrestStageGage` <br/> - `WireWeightGage` <br/> - `MaximumMinimumGage` <br/> - `WaterQuality` <br/> - `FieldMeter` <br/> - `Other` |
| SubLocation | N | |
| MeasurementDeviceManufacturer | N | |
| MeasurementDeviceModel | N | |
| MeasurementDeviceSerialNumber | N | |

