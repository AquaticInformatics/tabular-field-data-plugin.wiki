# ControlCondition Details

The ControlCondition definition derives from the [[Activity]] definition, and includes all of the base class properties.

| 14 Properties | Required | Description |
|---|---|---|
| Comment<br/>MergeWithComment<br/>MergeWithComments<br/>Time<br/>Times<br>DateOnly - v20.3+<br>TimeOnly - v20.3+<br/>Disabled - v21.4.12+ | N | 8 inherited [[Activity]] properties. |
| Party | N | |
| ConditionType | N | An item ID or name from the [configurable `Condition` list](./Configurable-Picklists) in the System Config page. |
| ControlCode | N | An item ID or name from the [configurable `Control Type` list](./Configurable-Picklists) in the System Config page. |
| ControlCleanedType | N | If set, must be one of these values: <br/> - `Unspecified` <br/> - `ControlCleaned` <br/> - `ControlNotCleaned` |
| DistanceToGage | N | Optional distance to the gage. |
| UnitId | N | Unit of the `DistanceToGage` value. |

