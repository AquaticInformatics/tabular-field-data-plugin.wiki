# OtherDischarge Details

v20.3+ adds TabularCSV support for "other" discharge activities, where typically only a discharge value is known.

The OtherDischarge definition derives from the [[DischargeActivity]] definition, and includes all of the base class properties.

| 45 Properties | Required | Description |
|---|---|---|
| All 43 properties | N | 43 inherited [[DischargeActivity]] properties. |
| SectionDischarge | N | If omitted, the `TotalDischarge` property value of the [[DischargeActivity]] will be used. |
| MonitoringMethod | N | The `QR` [[method code]] for the discharge measurement. |