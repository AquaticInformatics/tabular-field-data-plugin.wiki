# LevelSurvey Details

The LevelSurvey definition derives from the [[Core]] definition, and includes all of the base class properties.

| 8 Properties | Required | Description |
|---|---|---|
| Comment<br/>MergeWithComment<br/>MergeWithComments | N | 3 inherited [[Core]] properties. |
| OriginReferencePointName | Y | The named reference point must already be defined for this location, or the visit will not be imported. |
| Party | N | |
| Method | N | An item ID or name from the configurable `Level Survey Method` list in the System Config page. |
| [`[LevelSurveyMeasurement]`](./LevelSurveyMeasurements)<br/>[`[[LevelSurveyMeasurements]]`](./LevelSurveyMeasurements) | N | A list of level survey measurements. |

