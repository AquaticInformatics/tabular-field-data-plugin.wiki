# Calibration Details

The Calibration definition derives from the [[Activity]] definition, and includes all of the base class properties.

| 24 Properties | Required | Description |
|---|---|---|
| Comment<br/>MergeWithComment<br/>MergeWithComments<br/>Time<br/>Times<br>DateOnly - v20.3+<br>TimeOnly - v20.3+ | N | 7 inherited [[Activity]] properties. |
| Value | Y | |
| ParameterId | Y | |
| UnitId | Y | |
| Party | N | |
| CalibrationType | N | If set, must be one of: <br/> - `PreCalibration` <br/> - `Calibration` <br/> - `PostCalibration` <br/> - `CheckbarAsFound` <br/> - `CheckbarAsChanged` |
| Method | N | |
| Publish | N | |
| SensorUniqueId | N | |
| SubLocation | N | |
| Standard | N | |
| MeasurementDeviceManufacturer | N | |
| MeasurementDeviceModel | N | |
| MeasurementDeviceSerialNumber | N | |
| StandardDetailsLotNumber | N | |
| StandardDetailsStandardCode | N | |
| StandardDetailsExpirationDate | N | |
| StandardDetailsTemperature | N | |

