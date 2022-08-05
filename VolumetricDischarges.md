# VolumetricDischarge Details

v20.3+ adds TabularCSV support for volumetric discharge activities.

The VolumetricDischarge definition derives from the [[DischargeActivity]] definition, and includes all of the base class properties.

| 53 Properties | Required | Description |
|---|---|---|
| All 47 properties | N | 47 inherited [[DischargeActivity]] properties. |
| SectionDischarge | N | If omitted, the `TotalDischarge` property value of the [[DischargeActivity]] will be used. |
| ContainerVolume | N | The size of the container useds for any measurements. |
| ContainerUnitId | N | The unit ID of the container, which must be part of the `Volume` unit group. |
| IsObserved | N | Can be set to `true` or `false` to indicate if container measurements were performed. If omitted, defaults to `true` if any volumetric readings exist. |
| [Reading](#volumetricreading-details)<br>[Readings](#volumetricreading-details) | N | A list of volumetric readings. |

# VolumetricReading Details

| 8 Properties | Required | Description |
|---|---|---|
| IsUsed | N | If omitted, defaults to `true`. |
| Name | Y | Each volumetric reading must have an non-empty name. |
| Discharge | N | The flow measured over the duration of the reading. |
| DurationSeconds | N | The duration of the reading in seconds. |
| StartingVolume | N | The container volume at the start of the reading. |
| EndingVolume | N | The container volume at the end of the reading. |
| VolumeChange | N | The change in container volume over the duration of the reading. |
| Disabled - v21.4.12+ | N | When `'true'` the activity will not be imported, even when other properties are set. See [[Disabled activities]] for more details. |
