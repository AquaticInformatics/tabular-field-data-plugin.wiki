# PanelDischargeSummaryDetails

The PanelDischargeSummarydefinition derives from the [[DischargeActivity]] definition, and includes all of the base class properties.

| 62 Properties | Required | Description |
|---|---|---|
| All 45 properties | N | 45 inherited [[DischargeActivity]] properties. |
| SectionDischarge | N | If omitted, the `TotalDischarge` property value of the [[DischargeActivity]] will be used. |
| StartPoint | N | If set, must be one of: <br/> - `LeftEdgeOfWater` <br/> - `RightEdgeOfWater` |
| DischargeMethod | N | If set, must be one of: <br/> - `MidSection` <br/> - `MeanSection` |
| VelocityAverageValue | N | |
| VelocityObservationMethod | N | If set, must be one of: <br/> - `OneAtPointFive` <br/> - `OneAtPointSix` <br/> - `OneAtPointTwoAndPointEight` <br/> - `OneAtPointTwoPointSixAndPointEight` <br/> - `FivePoint` <br/> - `SixPoint` <br/> - `ElevenPoint` <br/> - `Surface` |
| DeploymentMethod | N | If set, must be one of: <br/> - `Unspecified` <br/> - `Wading` <br/> - `BridgeUpstreamSide` <br/> - `BridgeDownstreamSide` <br/> - `Cableway` <br/> - `Ice` <br/> - `MannedMovingBoat` <br/> - `StationaryBoat` <br/> - `RemoteControlledBoat` <br/> - `Other` <br/> - `Boat` <br/> - `BridgeCrane` |
| NumberOfVerticals | N | Supported by AQTS 2020.2-or-newer. |
| MeterSuspension | N | If set, must be one of: <br/> - `Unspecified` <br/> - `TopSettingWadingRod` <br/> - `RoundRod` <br/> - `PackReel` <br/> - `AReel` <br/> - `BReel` <br/> - `EReel` <br/> - `Handline` <br/> - `RigidBoatMount` <br/> - `TetheredBoat` <br/> - `IceSurfaceMount` |
| MeterCalibrationSerialNumber | N* | If set, all three properties must be set to non-empty strings: <br/> - `MeterCalibrationSerialNumber` <br/> - `MeterCalibrationModel` <br/> - `MeterCalibrationManufacturer` <br/><br/>Otherwise, none of the three properties should be set. |
| MeterCalibrationModel | N* | If set, all three properties must be set to non-empty strings: <br/> - `MeterCalibrationSerialNumber` <br/> - `MeterCalibrationModel` <br/> - `MeterCalibrationManufacturer` <br/><br/>Otherwise, none of the three properties should be set. |
| MeterCalibrationManufacturer | N* | If set, all three properties must be set to non-empty strings: <br/> - `MeterCalibrationSerialNumber` <br/> - `MeterCalibrationModel` <br/> - `MeterCalibrationManufacturer` <br/><br/>Otherwise, none of the three properties should be set. |
| MeterCalibrationConfiguration | N | |
| MeterCalibrationFirmwareVersion | N | |
| MeterCalibrationSoftwareVersion | N | |
| MeterType | N | If set, must be one of: <br/> - `Unspecified` <br/> - `SidewaysLookingAdvm` <br/> - `UpwardLookingAdvm` <br/> - `Estimated` <br/> - `Adcp` <br/> - `Adv` <br/> - `ElectromagneticVelocityMeter` <br/> - `IceVaneMeter` <br/> - `PolymerCupAaMeter` <br/> - `PolymerCupPygmyMeter` <br/> - `OpticalCurrent` <br/> - `HorizontalShaft` <br/> - `PriceAa` <br/> - `Pygmy` <br/> - `Radar` <br/> - `TimeOfTravel` <br/> - `Nwis48TransferredVelocity` <br/> - `UltrasonicMeter` |
| [`[MeterCalibrationEquation]`](./MeterCalibrationEquations)<br/>[`[[MeterCalibrationEquations]]`](./MeterCalibrationEquations) | N | A list of meter calibration equations. |

