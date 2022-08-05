# PanelDischargeSummaryDetails

The PanelDischargeSummarydefinition derives from the [[DischargeActivity]] definition, and includes all of the base class properties.

| 64 Properties | Required | Description |
|---|---|---|
| All 47 properties | N | 47 inherited [[DischargeActivity]] properties. |
| SectionDischarge | N | If omitted, the `TotalDischarge` property value of the [[DischargeActivity]] will be used. |
| StartPoint | N | If set, must be one of: <br/> - `LeftEdgeOfWater` <br/> - `RightEdgeOfWater`<br/><br/>The AQTS Field Data UI allows the property to remain unset (blank), but the field data plugin interface requires a value, so it defaults to `LeftEdgeOfWater`. |
| DischargeMethod | N | If set, must be one of: <br/> - `MidSection` <br/> - `MeanSection` |
| VelocityAverageValue | N | |
| VelocityObservationMethod | N | If set, must be one of: <br/> - `OneAtPointFive` <br/> - `OneAtPointSix` <br/> - `OneAtPointTwoAndPointEight` <br/> - `OneAtPointTwoPointSixAndPointEight` <br/> - `FivePoint` <br/> - `SixPoint` <br/> - `ElevenPoint` <br/> - `Surface` |
| DeploymentMethod | N | If set, must be one of: <br/> - `Unspecified` <br/> - `Wading` <br/> - `BridgeUpstreamSide` <br/> - `BridgeDownstreamSide` <br/> - `Cableway` <br/> - `Ice` <br/> - `MannedMovingBoat` <br/> - `StationaryBoat` <br/> - `RemoteControlledBoat` <br/> - `Other` <br/> - `Boat` <br/> - `BridgeCrane` |
| NumberOfVerticals | N | Supported by AQTS 2020.2-or-newer. |
| MeterSuspension | N | If set, must be one of: <br/> - `Unspecified` <br/> - `TopSettingWadingRod` <br/> - `RoundRod` <br/> - `PackReel` <br/> - `AReel` <br/> - `BReel` <br/> - `EReel` <br/> - `Handline` <br/> - `RigidBoatMount` <br/> - `TetheredBoat` <br/> - `IceSurfaceMount` |
| MeterCalibrationSerialNumber | N* | If set, all three properties must be set to non-empty strings: <br/> - `MeterCalibrationSerialNumber` <br/> - `MeterCalibrationModel` <br/> - `MeterCalibrationManufacturer` <br/><br/>Otherwise, none of the three properties should be set. <br/><br/>Additionally, a `MeterType` must be set when the serial number, model, and manufacturer are set. |
| MeterCalibrationModel | N* | If set, all three properties must be set to non-empty strings: <br/> - `MeterCalibrationSerialNumber` <br/> - `MeterCalibrationModel` <br/> - `MeterCalibrationManufacturer` <br/><br/>Otherwise, none of the three properties should be set. <br/><br/>Additionally, a `MeterType` must be set when the serial number, model, and manufacturer are set. |
| MeterCalibrationManufacturer | N* | If set, all three properties must be set to non-empty strings: <br/> - `MeterCalibrationSerialNumber` <br/> - `MeterCalibrationModel` <br/> - `MeterCalibrationManufacturer` <br/><br/>Otherwise, none of the three properties should be set. <br/><br/>Additionally, a `MeterType` must be set when the serial number, model, and manufacturer are set. |
| MeterCalibrationConfiguration | N | |
| MeterCalibrationFirmwareVersion | N | |
| MeterCalibrationSoftwareVersion | N | |
| MeterType | N | Must be set when the `MeterCalibrationSerialNumber`, `MeterCalibrationModel`, and `MeterCalibrationManufacturer` properties are set.<br/><br/>If set, must be one of: <br/> - `Unspecified` <br/> - `SidewaysLookingAdvm` <br/> - `UpwardLookingAdvm` <br/> - `Estimated` <br/> - `Adcp` <br/> - `Adv` <br/> - `ElectromagneticVelocityMeter` <br/> - `IceVaneMeter` <br/> - `PolymerCupAaMeter` <br/> - `PolymerCupPygmyMeter` <br/> - `OpticalCurrent` <br/> - `HorizontalShaft` <br/> - `PriceAa` <br/> - `Pygmy` <br/> - `Radar` <br/> - `TimeOfTravel` <br/> - `Nwis48TransferredVelocity` <br/> - `UltrasonicMeter` |
| [`[MeterCalibrationEquation]`](./MeterCalibrationEquations)<br/>[`[[MeterCalibrationEquations]]`](./MeterCalibrationEquations) | N | A list of meter calibration equations. |

