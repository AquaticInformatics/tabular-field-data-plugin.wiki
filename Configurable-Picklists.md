Some of the field data fields are mapped to one of the configurable drop-down lists, accessible from the System Config page.

The field data plugin framework refers to these drop-down lists as "picklists".

![Configurable drop-down lists](https://raw.githubusercontent.com/AquaticInformatics/tabular-field-data-plugin/master/docs/images/SystemConfig-DropdownLists.png)

In the screenshot above, you can see three choices for the `Bottom Estimate Method`, a drop-down list selection available for ADCP measurements.

The values parsed by the Tabular plugin can match either the `List Item ID` or the `List Item Name` values.

### Picklist matching is case-sensitive!

Unlike most of the text processing in the Tabular plugin, which tries to be case-insensitive whenever possible, the picklist matching logic is done by the framework, not the Tabular plugin, and this matching is case-sensitive.

```toml
[AdcpDischarge]
BottomEstimateMethod = 'POWR' # This list ID will work
BottomEstimateMethod = 'Power' # So would this list name.
BottomEstimateMethod = 'power' # This will fail (list item match logic is case-sensitive)
```

### Tabular CSV properties which map to picklists

These properties map to a configurable drop-down list in the System Config page.

| Item Property | List Name |
| --- | --- |
| `[ControlCondition.ConditionType]` | `Condition` |
| `[ControlCondition.ControlCleanedType]` | `Control Type` |
| `[Reading.Qualifiers]` | `Reading Qualifier Type` |
| `[AdcpDischarge.TopEstimateMethod]` | `Top Estimate Method` |
| `[AdcpDischarge.BottomEstimateMethod]` | `Bottom Estimate Method` |
| `[AdcpDischarge.NagivationMethod]` | `Navigation` |

