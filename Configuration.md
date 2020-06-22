# Configuration Details

The Configuration definition derives from the [TimeRangeActivity](./TimeRangeActivity) definition, and includes all of the base class properties.

| PropertyName | Required | Description |
|---|---|---|
| Id | N | An identification name for this configuration, used in debugging messages when something goes wrong. If omitted, the name of source TOML file or global settings will be used. |
| Priority | N | Defaults to `Priority = 1`. Configurations are processed in priority order, starting from 1, and incrementing upwards until all configurations have been tried. Configurations with a value of 0 or less and considered disabled. `Priority` values do not need to be unique or consecutive. |
| Separator | N | Defaults to `Separator = ','`. A single character string, describing the character used to separate columns in the CSV file. If you have tab-delimited file, you would use `Separator = '\t'` |
| LocaleName | N | Defaults to `LocaleName = "en-US"`. The locale can be used to parse numbers and dates in a specific locale. <br/><br/> Use `Locale = 'es-ES'` to use the generic Spanish locale when parsing values. |
| PrefaceRowCount | N | |
| PrefaceEndsWith | N | |
| PrefaceEndsBefore | N | |
| PrefaceMustContain | N | |
| PrefaceMustMatchRegex | N | |
| MaximumPrefaceLines | N | Defaults to `MaximumPrefaceLines = 50`. When a preface is configured, stop processing if the number of preface lines exceeds this value. Use `MaximumPrefaceLines = 0` to disable this limit check. |
| HeaderRowCount | N | |
| NoDataRowsExpected | N | When `true`, all data must come from a `PrefaceRegex` source. |
| CommentLinePrefix | N | |
| [[StrictMode]] | N | Defaults to `StrictMode = true`. Enables or disables some strict configuration validation logic, which will warn you if your configuration makes no sense. |
| Location | N | |
| [[Visit]] | N | |
| [[ControlCondition]] | N | |
| Reading | N | |
| [[Readings]] | N | |
| Inspection | N | |
| [[Inspections]] | N | |
| Calibration | N | |
| [[Calibrations]] | N | |
| AdcpDischarge | N | |
| [[AdcpDischarges]] | N | |
| PanelDischargeSummary | N | |
| [[PanelDischargeSummaries]] | N | |
| LevelSurvey | N | |
| [[LevelSurveys]] | N | |
| [[Aliases]] | N | A powerful configuration mechanism to map values from CSV into different values required by AQTS. |

