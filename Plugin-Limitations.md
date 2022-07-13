# Things the TabularCSV plugin cannot do

Our goal is to have this page be completely empty!

But any significantly useful piece of software will have bugs/limitations, and TabularCSV is no different. So this page lists some known pain-points with the TabularCSV plugin.

If you encounter something else, you can take any/all of these actions:
- Open a support ticket on [our Support Portal](https://aquaticinformatics.deskpro.com/)
- [Raise an Issue](https://github.com/AquaticInformatics/tabular-field-data-plugin/issues) on the Issues page.
- Fix the bug yourself if you have .NET programming skillz, and [raise a pull request](https://github.com/AquaticInformatics/tabular-field-data-plugin/pulls). We are always happy to accept outside contributions.

## Full feature parity with the Field Data user interface

The [AQTS 2020.3 release](https://github.com/AquaticInformatics/aquarius-field-data-framework/tree/master/docs#aqts-20203---framework-version-210) extended the plugin framework to support nearly every field (250-ish) that can be added manually in the Field Data browser app. But a few fields didn't make it (not intentionally, it's just an open bug that these few properties can only be set manually).

The TabularCSV plugin can only set properties exposed in the plugin interface, so if a property is missing from the interface then your TOML configuration will not be able to set it.

- DischargeChannel.MeasurementLocationToGage and DischargeChannel.DistanceToGage can't be set.
- PanelDischargeSummary.StartPoint defaults to `LeftEdgeOfWater` if not set, while the Field Data UI will remain blank if not set.

## No panel-by-panel measurement support

The [`[PanelDischargeSummary]`](https://github.com/AquaticInformatics/tabular-field-data-plugin/wiki/PanelDischargeSummaries) section can be used to import some top-level details of panel discharge (ie. "I made a 20-panel discharge measurement of 100 cfs"), but cannot import the 20 individual panel observations (ie. "Panel 1 at the 0 ft tagline had no discharge, Panel 2 at the 2 ft tagline had 2 cfs, ...")

So without the 20 individual panel measurements, you won't get the pretty cross-section velocity graph.

The plugin framework definitely supports multi-panel measurements. The [FlowTracker2](https://github.com/AquaticInformatics/flowtracker2-field-data-plugin), [SxSPro](https://github.com/AquaticInformatics/sxs-pro-field-data-plugin), and [AquaCalc 5000](https://github.com/AquaticInformatics/aquacalc-5000-field-data-plugin) plugins can each import detailed panel measurements.

But we still need to figure out a way for TabularCSV plugin to identify and support the individual point-velocity observations, yet remain compatible with all the existing TOML configurations in active use by our customers.

## No Cross-Section Survey support

The existing [CrossSection plugin](https://github.com/AquaticInformatics/cross-section-field-data-plugin) can be used instead.

If you have both cross-section activities and other activities to import into a same-day visit, you will need to use the [MultiFile plugin](https://github.com/AquaticInformatics/aquarius-field-data-framework/tree/master/src/MultiFile#multifile-field-data-plugin) approach:
- Enable the MultiFile plugin in your app server
- Create a ZIP archive with your tabular CSV file and your cross-section CSV at the root of the ZIP archive
- Upload the ZIP archive, and the MultiFile plugin will do its magic, sending the cross-section CSV to the CrossSection plugin and the tabular CSV to the TabularCSV plugin.