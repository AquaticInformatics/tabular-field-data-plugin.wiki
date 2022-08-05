# GageAtZeroFlow Details

v20.3+ adds TabularCSV support for gage height at zero flow activities.

The GageAtZeroFlow definition derives from the [[Activity]] definition, and includes all of the base class properties.

| 16 Properties | Required | Description |
|---|---|---|
| Comment<br/>MergeWithComment<br/>MergeWithComments<br/>Time<br/>Times<br>DateOnly - v20.3+<br>TimeOnly - v20.3+<br/>Disabled - v21.4.12+ | N | 8 inherited [[Activity]] properties. |
| UnitId | Y | Unit of the `GageHeight`, `Stage`, or `WaterDepth` values. |
| GageHeight| Y* | For *Observed* values, the gage height at zero flow. |
| Stage| Y* | For *Calculated* values, the stage level at zero. |
| WaterDepth| Y* | For *Calculated* values, the depth of the water at zero flow. |
| Certainty | N | |
| Party | N | |
|  [`[ApplicableSinceTime]`](./Timestamp)<br/>[`[[ApplicableSinceTimes]]`](./Timestamp) | N | |

- For *Observed* values, the `GageHeight` property is required.
- For *Calculated* values, both the `Stage` and `WaterDepth` properties are required. The calculated height will be `Value = Stage - WaterDepth`.
