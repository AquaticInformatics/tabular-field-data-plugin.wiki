# TimeRangeActivity Details

The TimeRangeActivity definition derives from the [[Activity]] definition, and includes all of the base class properties.

| 16 Properties | Required | Description |
|---|---|---|
| Comment<br/>MergeWithComment<br/>MergeWithComments<br/>Time<br/>Times<br/>DateOnly - v20.3+<br>TimeOnly - v20.3+<br/>Disabled - v21.4.12+ | N | 8 inherited [[Activity]] properties. |
| [`[StartTime]`](./Timestamp)<br/>[`[[StartTimes]]`](./Timestamp)<br/>[`[StartDateOnly]`](./Timestamp) - v20.3+<br/>[`[StartTimeOnly]`](./Timestamp) - v20.3+ | N | A list of timestamp definitions, combined into a single starting moment in time. |
| [`[EndTime]`](./Timestamp)<br/>[`[[EndTimes]]`](./Timestamp)<br/>[`[EndDateOnly]`](./Timestamp) - v20.3+<br/>[`[EndTimeOnly]`](./Timestamp) - v20.3+ | N | A list of timestamp definitions, combined into a single ending moment in time. |

- The `[StartTime]`, `[StartTimeOnly]`, `[StartDateOnly]`, and `[[StartTimes]]` properties will be combined into a single start time for the activity.
- The `[EndTime]`, `[EndTimeOnly]`, `[EndDateOnly]`, and `[[EndTimes]]` properties will be combined into a single end time for the activity.

The interval for the activity will span from the start to the end.

- If no start nor end time is specified, the activity's `[Time]`, `[TimeOnly]`, `[DateOnly]`, and `[[Times]]` properties will be used to create an activity that occurs at that single moment in time.
- If no start, end, nor activity time is specified, the visit's start and end times will be used. 

## v20.3 adds `StartDateOnly`, `StartTimeOnly`, `EndDateOnly`, and `EndTimeOnly` properties for simpler parsing

Just like their [`DateOnly` and `TimeOnly` counterparts](./Activity#v203-adds-dateonly-and-timeonly-properties-for-simpler-parsing), you can now parse dates and times from separate CSV columns for your start and end times.