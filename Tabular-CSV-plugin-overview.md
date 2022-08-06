The Tabular CSV plugin allows for many types of CSV files (and now [Excel files too!](./Importing-Excel-files)) to be imported into AQUARIUS Time Series as field visits.

[Test drive the plugin here](https://aquaticinformatics.github.io/tabular-field-data-plugin/test-drive/), from the comfort of your browser!

The plugin uses a "[[Configuration]]" to describe how to parse its CSV data.

A configuration is a text file using the [[TOML Syntax]] to include instructions on where to find data fields in the CSV file.

## Want to import a big field visit CSV with many rows for many locations?

It's important to understand when you should [[Use with the FieldVisitHotFolderService]] to avoid running out of disk space on your AQTS app server.

- If your CSV file has under a hundred data rows, you're probably fine using the TabularCSV plugin directly on the app server.
- When your CSV grows larger than that, you should probably use the TabularCSV plugin with the FieldVisitHotFolderService to keep your storage utilization sane.

## Areas of a CSV file

The Tabular plugin considers each CSV file to have 4 areas:

- **Preface** (an optional area, a set of text lines, from which data can be extracted)
- **[[Header]]** (an optional area, usually a single line, with one header column for every data column)
- **DataRows** (the area of repeating data. Each line is parsed indepedently of other data row lines)
- **Footer** (an optional area, supported from v20.3.16+, which marks the end of data rows. Once the footer is encountered, parsing will stop)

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

[Visit]
Party = '/^Authorized user: (?<value>.*)$/' # Extract the party from the preface using a regular expression

[Reading]
Value = '@Temp'
ParameterId = 'TA'
UnitId = 'degC'
```

## Data rows can be sparse!

A very important behaviour of the Tabular CSV plugin is that it allows _sparse_ data rows.

The plugin will use the configuration determine the largest possible type of activities to be parsed from each data row, but if activity data is omitted from the row, that activity will be skipped.

Consider the following CSV, parsed by the configuration above:

```csv
Location, Time, Temp
LOC1, 2020-04-01T00:00:00Z, 12.5
LOC3, 2018-07-01T00:00:00Z
LOC2, 1988-04-01T00:00:00Z, -2.5
```

This will create 3 visits:
- A visit in LOC1 on April 1st, 2020 with a temperature reading of 12.5 degrees.
- A visit in LOC2 on April 1st, 1988 with a temperature reading of negative 2.5 degrees.
- A visit in LOC3 on July 1st, 2018, with no readings at all.

Sparse data row support is a key feature which enables much of the flexibility of the Tabular CSV plugin.

Sometimes your CSV can be very sparse, with multiple [`[[Readings]]`](./Readings) configurations. You may want to consider setting `SkipVisitIfNoActivities = true` to avoid creating empty visits (with only a timestamp) when all the reading columns are empty.

## Processing sequence is controlled by the `Priority` value

The plugin can have many active configurations at once, and as CSV files are uploaded to the plugin, each configuration will attempt to parse the CSV data according to its configuration. If a configuration is unable to parse the CSV file, then next configuration is tried. The first configuration that can successfully parse the CSV file will "win", and the extracted data will be submitted to AQTS.

Configurations are tried in order, according to their `Priority` value. Lower `Priority` values will be tried before higher values. A `Priority` value of 0 or less will disable the configuration from attempting to parse any CSV files. The `Priority` value defaults to 1, and can be explicitly set anywhere near the top of the configuration, before any `[section]` in square brackets.

```toml
Location = '@Location'
Priority = 10 # Make this configuration run after most other configurations

# ... other settings ...
[Reading]
# ...
```

- Each configuration has an integer `Priority` value, which defaults to 1.
- Configurations with a `Priority` value of 0 or lower are considered disabled, and are never used to parse the CSV files.
- The remaining configurations (those with a positive `Priority` value) are processed in order, from lowest to highest, until a configuration is able to parse rows from the CSV.
- `Priority` values don't need to be sequential. It is totally fine to have two configurations, one with `Priority = 12` and another with `Priority = 300`.
- When two or more configurations have the same `Priority` value, their relative processing order is essentially random.
- It is fine to have multiple TOML configurations at the same priority, when the CSV header signatures are different enough.
- But if one configuration's expected header names is a complete subset of another configuration's expected header names, then you'll probably need to tweak their `Priority` values to get sane parsing behaviour.

## Where are the configurations stored?

The answer depends upon where the the Tabular plugin is running, but generally speaking, the configuration files are stored either in the AQTS database, or in versions before AQTS 2020.2, directly on the app server's file system.

See [this topic](https://github.com/AquaticInformatics/tabular-field-data-plugin#where-is-each-configuration-file-stored) for details.

| System | TOML storage location | Configuration filenames |
|---|---|---|
| AQTS 2020.2-or-newer | Stored in the DB as Global Settings, editable from the System Config page. <br/><br/> Hooray! You don't need direct access to the AQTS app server file system! | **Group**: `FieldDataPluginConfig-TabularCsv`<br/>**Key**: _A name you choose_ (alphanumeric, underscore, or dashes. No whitespace or periods)<br/>**Value**: _Paste your multi-line TOML configuration text here_ |
| Field Visit Hot Folder Service<br/><br/>**v20.2-or-newer** | By default, all TOML configurations are fetched from the AQTS server's `FieldDataPluginConfig-TabularCsv` global setting group.<br/><br/>You can override this behaviour with the service's `/PluginSetting=TabularCsv=@path\To\config.toml` option to use a TOML configuration only accessible to the computer running the Field Visit Hot Folder Service.  | n/a |
| AQTS 2020.1<br/>AQTS 2019.4 | `%ProgramData%\Aquatic Informatics\AQUARIUS Server\Configuration\TabularCSV` <br/><br/> You may need to create this folder on the AQTS app server. | Configuration files can have any name, but must use the `.toml` file extension. |
| Field Visit Hot Folder Service<br><br/>**v20.1.x**<br/>**v19.4.x** | `%ProgramData%\Aquatic Informatics\AQUARIUS Server\Configuration\TabularCSV` <br/><br/> You may need to create this folder on the computer running the Field Visit Hot Folder Service. | Configuration files can have any name, but must use the `.toml` file extension. |