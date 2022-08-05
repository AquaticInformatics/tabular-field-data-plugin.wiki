# Calibration Details

The Calibration definition derives from the [[Activity]] definition, and includes all of the base class properties.

| 25 Properties | Required | Description |
|---|---|---|
| Comment<br/>MergeWithComment<br/>MergeWithComments<br/>Time<br/>Times<br>DateOnly - v20.3+<br>TimeOnly - v20.3+<br/>Disabled - v21.4.12+ | N | 8 inherited [[Activity]] properties. |
| Value | Y | |
| ParameterId | Y | |
| UnitId | Y | |
| Party | N | |
| CalibrationType | N | If set, must be one of: <br/> - `PreCalibration` <br/> - `Calibration` <br/> - `PostCalibration` <br/> - `CheckbarAsFound` <br/> - `CheckbarAsChanged` |
| Method | N | If set, must be one of the parameter-specific [[Method Code]] values shown in the **System Config** app's **Methods** tab. If blank/empty, the calibration will be imported with the `DefaultNone` method code, which applies to all parameters.<br/><br/>This is the **Method Code** value, not the **Method Name** value. (ie. `HGENCODER`, not `Encoder`) |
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

