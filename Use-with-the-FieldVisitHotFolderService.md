The [Field Visit Hot Folder Service](https://github.com/AquaticInformatics/aquarius-field-data-framework/tree/master/src/FieldVisitHotFolderService#field-visit-hot-folder-service) can be used with any plugin (including the Tabular CSV plugin) to:
- Monitoring a folder for new files (like your CSV file)
- Parse data any detected files with any plugin (including Tabular)
- Connect to your AQTS system and figure out which data is "new"
- Only upload the new field data to AQTS, avoiding the creation of any duplicate field data.

### Survey123 or GoCanvas users typically need to use the FieldVisitHotFolderService

Both the [Survey123](https://survey123.arcgis.com/) and [GoCanvas](https://www.gocanvas.com/) products offer easy CSV exports of their collected form data. Each of these CSV exports tend to be cummulative.

- The CSV export you receive on Monday may have 20 survey results.
- The next CSV export you receive on Wednesday will contain the 20 survey result rows you received on Monday, **plus** 5 new surveys collected on Tuesday.

The FieldVisitHotFolderService will automatically realize that there are only 5 new results to upload, and will not accidentally reimport the earlier 20 rows as duplicates.

### The Tabular CSV plugin can allow you to create many, many visits from a single CSV file.

The Tabular CSV plugin makes it easy to import many rows of data.

The plugin also makes it **suprisingly easy** to run out of disk space on your AQTS app server if you are not careful.

The [Field Visit Hot Folder Service](https://github.com/AquaticInformatics/aquarius-field-data-framework/tree/master/src/FieldVisitHotFolderService#field-visit-hot-folder-service) can be used to avoid this problem too.

### The Problem: Each uploaded visit gets its own copy of the original CSV data

All AQTS versions (including 2020.2) have the behaviour of attaching a copy of the uploaded field data file to every visit created. This is true for all data parsed by a plugin like Tabular or from the FlowTracker2 plugin, or from any of the built-in field data parsers like AquaCalc Pro.

That behaviour is fine and good when one data file maps to one and only one visit.

But the Tabular plugin makes each data row create its own field visit and that increases the likelihood of the duplicated storage problem.

### This a true story!

Consider this real-world scenario:
- A 12 MB CSV file with 20,000 field visit readings from 8000 separate visits
- Each of the 8000 uploaded visits gets its own copy of the 12 MB CSV file
- 8000 x 12 MB is 96 gigabytes of BLOB storage.

This actually occurred at a customer site, using the older StageDischargeReadings plugin. Adding 96 GB of BLOB storage caused their AQTS app server to run out of disk space and many APIs started to fail. The system recovery was painful, having to restore the previous night's DB and BLOB storage backups.

The Tabular plugin is also equally capable of driving this same out-of-BLOB-storage scenario if you aren't careful.

### Use the Tabular plugin from within the [FieldVisitHotFolderService](https://github.com/AquaticInformatics/aquarius-field-data-framework/tree/master/src/FieldVisitHotFolderService#field-visit-hot-folder-service) to avoid exhausting BLOB storage

The [Field Visit Hot Folder Service](https://github.com/AquaticInformatics/aquarius-field-data-framework/tree/master/src/FieldVisitHotFolderService#field-visit-hot-folder-service) is a free tool which can run plugins (like Tabular) locally, on any Windows computer, instead of within AQTS, and only send small bits of new field visit data to AQTS.

When the FieldVisitHotFolderService uploads new data to AQTS, it will "slice up" each visit, and only send that visit's data in the upload request.

So in the "true story" scenario above, each of the 8000 visits only had a small data file (roughly 12 MB divided by 8000, so about 1.5 KB of data per visit), and the AQTS system never ran out of BLOB storage.

### Do I have to use the Tabular plugin only with the FieldVisitHotFolderService?

The right answer depends on how your data is structured. That is something you control (or at least manage somehow) and isn't something Aquatic Informatics has any control over.

So if your CSV data is location-specific, with only a few dozen or hundred rows per file, then that can very likely run directly on the AQTS app server.

But if you are using the Tabular plugin to perform a "bulk import" of an entire network of field data, then you should probably be using the Field Visit Hot Folder service to avoid running out of disk space.

If not, then you may find out how good your restore-from-backup procedure really is.

(Remember: an untested recovery procedure is the same thing as having no backup at all!)