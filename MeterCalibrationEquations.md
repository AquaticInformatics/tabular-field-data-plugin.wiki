# MeterCalibrationEquation Details

The MeterCalibrationEquation definition describes a calibration line that maps the X axis (revolutions) onto the Y axis (velocity).

The calibration equation is expressed in the form of `velocity = revolutions * slope + intercept`, with an optional range of applicable values for `revolutions`.

| 6 Properties | Required | Description |
|---|---|---|
| Slope | Y | The slope of the X/Y line of this calibration. Negative slopes are not allowed. |
| RangeStart | N | The start of the X range to which this calibration applies. |
| RangeEnd | N | The end of the X range to which this calibration applies. |
| Intercept | Y | The intercept of the calibration line when X = `0`. |
| InterceptUnitId | Y | The unit of the intercept. This should be a unit in the `Velocity` unit group. |
| Disabled - v21.4.12+ | N | When `'true'` the activity will not be imported, even when other properties are set. See [[Disabled activities]] for more details. |
