# AdcpDischarge Details

The AdcpDischarge definition derives from the [[DischargeActivity]] definition, and includes all of the base class properties.

| 66 Properties | Required | Description |
|---|---|---|
| All 47 properties | N | 47 inherited [[DischargeActivity]] properties. |
| SectionDischarge | N | If omitted, the `TotalDischarge` property value of the [[DischargeActivity]] will be used. |
| DeviceType | N | |
| DeploymentMethod | N | If set, must be one of: <br/> - `Unspecified` <br/> - `Wading` <br/> - `BridgeUpstreamSide` <br/> - `BridgeDownstreamSide` <br/> - `Cableway` <br/> - `MannedMovingBoat` <br/> - `RemoteControlledBoat` |
| MeterSuspension | N | If set, must be one of: <br/> - `Unspecified` <br/> - `RigidBoatMount` <br/> - `TetheredBoat` |
| NumberOfTransects | N | |
| MagneticVariation | N | |
| DischargeCoefficientVariation | N | |
| PercentageOfDischargeMeasured | N | |
| TransducerDepth | N | |
| VelocityAverageValue | N | |
| TopEstimateExponent | N | |
| TopEstimateMethod | N | An item ID or name from the [configurable `Top Estimate Method` list](./Configurable-Picklists) in the System Config page. |
| BottomEstimateExponent | N | |
| BottomEstimateMethod | N | An item ID or name from the [configurable `Bottom Estimate Method` list](./Configurable-Picklists) in the System Config page. |
| NavigationMethod | N | An item ID or name from the [configurable `Navigation` list](./Configurable-Picklists) in the System Config page. |
| FirmwareVersion | N | |
| SoftwareVersion | N | |
| DepthReference | N | If set, must be one of: <br/> - `Unspecified` <br/> - `BottomTrack` <br/> - `VerticalBeam` <br/> - `DepthSounder` <br/> - `Composite` |
| MeasurementDeviceManufacturer | N | |
| MeasurementDeviceModel | N | |
| MeasurementDeviceSerialNumber | N | |

