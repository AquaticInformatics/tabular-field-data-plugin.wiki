# ControlCondition Details

The ControlCondition definition derives from the [Activity](./Activity) definition, and includes all of the base class properties.

| PropertyName | Required | Description |
|---|---|---|
| Party | N | |
| ConditionType | N | An item ID or name from the configurable `Condition` list in the System Config page. |
| ControlCode | N | An item ID or name from the configurable `Control Type` list in the System Config page. |
| ControlCleanedType | N | If set, must be one of these values: <br/> - `Unspecified` <br/> - `ControlCleaned` <br/> - `ControlNotCleaned` |
| DistanceToGage | N | Optional distance to the gage. |
| UnitId | N | Unit of the `DistanceToGage` value. |

