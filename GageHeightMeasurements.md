# GageHeightMeasurement Details

The GageHeightMeasurement definition derives from the [[Activity]] definition, and includes all of the base class properties.

| 10 Properties | Required | Description |
|---|---|---|
| Comment<br/>MergeWithComment<br/>MergeWithComments<br/>Time<br/>Times<br>DateOnly - v20.3+<br>TimeOnly - v20.3+<br/>Disabled - v21.4.12+ | N | 8 inherited [[Activity]] properties. |
| Value | Y | When set, the parent [[DischargeActivity]] must specify a `DistanceUnitId` property to use for gage height values. |
| Include | N | |

The GageHeightMeasurement is always a child of one of the specific [[DischargeActivity]] types, so it will appear as a nested section:
- `[PanelDischargeSummary.GageHeightMeasurement]` or `[[PanelDischargeSummary.GageHeightMeasurements]]`
- `[AdcpDischarge.GageHeightMeasurement]` or `[[AdcpDischarge.GageHeightMeasurements]]`
- `[OtherDischarge.GageHeightMeasurement]` or `[[OtherDischarge.GageHeightMeasurements]]`
- `[VolumetricDischarge.GageHeightMeasurement]` or `[[VolumetricDischarge.GageHeightMeasurements]]`
- `[EngineeredStructureDischarge.GageHeightMeasurement]` or `[[EngineeredStructureDischarge.GageHeightMeasurements]]`

