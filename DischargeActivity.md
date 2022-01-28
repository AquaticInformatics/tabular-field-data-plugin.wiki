# DischargeActivity Details

The DischargeActivity definition derives from the [[TimeRangeActivity]] definition, and includes all of the base class properties.

| 46 Properties | Required | Description |
|---|---|---|
| Comment<br/>MergeWithComment<br/>MergeWithComments<br/>Time<br/>Times<br/>StartTime<br/>StartTimes<br/>EndTime<br/>EndTimes<br>DateOnly - v20.3+<br>TimeOnly - v20.3+<br>StartDateOnly - v20.3+<br>StartTimeOnly - v20.3+<br>EndDateOnly - v20.3+<br>EndTimeOnly - v20.3+ | N | 15 inherited [[TimeRangeActivity]] properties.<br/><br/>For AQTS 2020.2-or-newer, the optional `Time`/`Times` properties can be use specified to set the dicharge `MeasurementTime` value of the activity. |
| TotalDischarge | Y | |
| ChannelName | N | |
| Party | N | |
| MeasurementId | N | |
| DischargeUnitId | N | |
| AreaUnitId | N | |
| AreaValue | N | |
| DistanceUnitId | N | |
| WidthValue | N | |
| VelocityUnitId | N | |
| MeanIndexVelocity | N | |
| ShowInDataCorrection | N | |
| ShowInRatingDevelopment | N | |
| PreventAutomaticPublishing | N | |
| AdjustmentType | N | If set, must be one of: <br/> - `Percentage` <br/> - `Amount` |
| AdjustmentAmount | N | If set, the total discharge is adjusted by this amount. |
| ReasonForAdjustment | N | If set, must be one of: <br/> - `Unspecified` <br/> - `Measured` <br/> - `AdjustedForStorage` <br/> - `AdjustedForOtherFlows` <br/> - `MainChannelFlowOnly` <br/> - `AdjustedForTidalEffect` <br/> - `AdjustedForOtherFactors` |
| GradeCode | N | |
| GradeName | N | |
| UncertaintyType | N | If set, must be one of: <br/> - `None` <br/> - `Quantitative` <br/> - `Qualitative` |
| QualityAssuranceComments | N | |
| QuantitativeUncertainty | N | |
| QualitativeUncertainty | N | If set, must be one of: <br/> - `Unspecified` <br/> - `Excellent` <br/> - `Good` <br/> - `Fair` <br/> - `Poor` |
| MeanGageHeightDurationHours | N | |
| ManuallyCalculatedMeanGageHeight | N | |
| MeanGageHeightDifferenceDuringVisit | N | |
| GageHeightComments - v21.3+ | N | |
| GageHeightAdjustmentAmount - v21.3+ | N | |
| GageHeightReferencePointName - v21.4.1 | N | If set, the named reference point must already be defined for this location. If not set, the gage height measurement is assumed to be the local assumed datum for the location. |
| [`[GageHeightMeasurement]`](./GageHeightMeasurements)<br/>[`[[GageHeightMeasurements]]`](./GageHeightMeasurements) | N | A list of gage height measurements for the discharge activity. |

