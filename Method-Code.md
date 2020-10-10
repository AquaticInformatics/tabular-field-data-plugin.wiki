# Method codes

Many supported activities (like [[Readings]], [[Calibrations]], [[LevelSurveys]], and [[OtherDischarges]]) have an optional `Method` property.

When set, the `Method` value must be one of the parameter-specific **Method Code** values shown in the **System Config** app's **Methods** tab.

If blank/empty, the item will be imported with the `DefaultNone` method code, which applies to all parameters.

This is the **Method Code** value, not the **Method Name** value. (ie. `HGENCODER`, not `Encoder`).

You may need to use [[Aliases]] to transform any invalid method codes into valid method codes for you AQTS system.
