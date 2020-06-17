# Timestamp Details

The Timestamp definition derives from the [Column](./Column) definition, and includes all of the base class properties.

| PropertyName | Required | Description |
|---|---|---|
| Format | N | Defaults to `Format = 'O', which is the [ISO 8601](https://docs.microsoft.com/en-us/dotnet/standard/base-types/standard-date-and-time-format-strings#the-round-trip-o-o-format-specifier) roundtrip format. <br/><br/> Any .NET custom date and time [format specifier](https://docs.microsoft.com/en-us/dotnet/standard/base-types/custom-date-and-time-format-strings) is supported. |
| Type | N | Defaults to `DateTimeOffset`. Must be one of: <br/> - `DateOnly` <br/> - `TimeOnly` <br/> - `DateTimeOnly` <br/> - `DateTimeOffset` <br/> - `DateAndSurvey123Offset` |
| UtcOffset | N | A UTC offset in one of these forms: <br/> - `+H` <br/> - `-H` <br/> - `+H:mm` <br/> - `-H:mm` <br/><br/> When not set, the UTC offset of the location owning the visit will be used. |

