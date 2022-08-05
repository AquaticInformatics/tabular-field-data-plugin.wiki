# EngineeredStructureDischarge Details

v20.3+ adds TabularCSV support for volumetric discharge activities.

The EngineeredStructureDischarge definition derives from the [[DischargeActivity]] definition, and includes all of the base class properties.

| 53 Properties | Required | Description |
|---|---|---|
| All 47 properties | N | 47 inherited [[DischargeActivity]] properties. |
| SectionDischarge | N | If omitted, the `TotalDischarge` property value of the [[DischargeActivity]] will be used. |
| StructureType | N | If set, must be one of these values: <br/> - `Unknown` (default value)<br/> - `Flume` <br/> - `Weir` <br/> - `Other` |
| StructureEquation | N | The equation used to model the structure's discharge. |
| MeanHead | N | The mean head value used to compute the discharge. |
| [Reading](#engineeredstructureheadreading-details)<br>[Readings](#engineeredstructureheadreading-details) | N | A list of head readings. |

# EngineeredStructureHeadReading Details

| 10 Properties | Required | Description |
|---|---|---|
| Comment<br/>MergeWithComment<br/>MergeWithComments<br/>Time<br/>Times<br>DateOnly<br>TimeOnly<br/>Disabled - v21.4.12+ | N | 8 inherited [[Activity]] properties. |
| IsUsed | N | If omitted, defaults to `true`. |
| Head | Y | The head value of the reading. |
