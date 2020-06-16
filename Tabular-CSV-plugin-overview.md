The Tabular CSV plugin allows for many types of CSV files to be imported into AQUARIUS Time Series as field visits.

The plugin uses a "[[Configuration]]" to describe how to parse its CSV data.

A configuration is a text file which includes instructions on where to find data fields in the CSV file.

## Areas of a CSV file

The Tabular plugin considers each CSV file to have 3 areas:

- **Preface** (an optional area, a set of text lines, from which data can be extracted)
- **Header** (an optional area, usually a single line, with one header column for every data column)
- **DataRows** (the area of repeating data. Each line is parsed indepedently of other data row lines)

Here is sample temperature CSV file, with a 3 line preface, one header row, and two data rows

```csv
Extracted by AUTODUMP.sql on 2019 October 20
Authorized user: Susan Smith
This manual extract was requested to complete a report.
Location, Time, Temp
LOC1, 2020-04-01T00:00:00Z, 12.5
LOC2, 1988-04-01T00:00:00Z, -2.5
```

The following configuration will import the 2 air temperature values as field visit readings in the appropriate locations:

```toml
Location = '@Location'
Time = '@Time'

[Reading]
Value = '@Temp'
ParameterId = 'TA'
UnitId = 'degC'
```
## Processing sequence

The plugin can have many active configurations at once, and as CSV files are uploaded to the plugin, each configuration will attempt to parse the CSV data according to its configuration. If a configuration is unable to parse the CSV file, then next configuration is tried. The first configuration that can successfully parse the CSV file will "win", and the extracted data will be submitted to AQTS.

Configurations are tried in order, according to their `Priority` value. Lower `Priority` values will be tried before higher values. A `Priority` value of 0 or less will disable the configuration from attempting to parse any CSV files.

## Where are the configurations stored?

The answer depends upon where the the Tabular plugin is running, but generally speaking, the configuration files are stored either on the AQTS app server's file system, or in the AQTS database itself.

See [this topic](https://github.com/AquaticInformatics/tabular-field-data-plugin#where-is-each-configuration-file-stored) for details.
