This page is intended for TabularCSV developers (a very small group), not for TabularCSV customers (a much wider group). This page isn't referenced directly from anywhere else in the public wiki, just to keep some of the noise down for customers.

# The BlazorTestDrive project

This [BlazorTestDrive](https://github.com/AquaticInformatics/tabular-field-data-plugin/tree/master/src/BlazorTestDrive) project is a Blazor WebAssembly project which:
- [Runs completely in browser](https://aquaticinformatics.github.io/tabular-field-data-plugin/test-drive/) hosted for free as a GitHub Pages static website.
- Doesn't communicate with any AQTS server
- Runs the latest build of the TabularCsv plugin in the browser
- Has a few example TOML configurations and CSV data which gets successfully parsed by the configuration
- Allows a customer to test their own TOML with their own CSV file

# Testing the project locally

Just load the `TabularCsv.sln` and start the `BlazorTestDrive` project in the debugger (F5). You'll be able to test everything locally before deploying any changes to the live GitHub site.

# Deploying a code change to GitHub pages

- Open a local bash prompt
- CD to the `docs` folder
- Run the `publish-test-drive.sh` script

```sh
$ cd docs
$ ./publish-test-drive.sh
  Determining projects to restore...
 ...
  BlazorTestDrive -> C:\git\tabular-field-data-plugin\src\BlazorTestDrive\bin\Release\net6.0\BlazorTestDrive.dll
  BlazorTestDrive (Blazor output) -> C:\git\tabular-field-data-plugin\src\BlazorTestDrive\bin\Release\net6.0\wwwroot
  Optimizing assemblies for size, which may change the behavior of the app. Be sure to test after publishing. See: https://aka.ms/dotnet-illink
  Compressing Blazor WebAssembly publish artifacts. This may take a while...
  BlazorTestDrive -> C:\git\tabular-field-data-plugin\docs\release\
```
- Commit the changes in the `docs/test-drive/_framework` folder into your feature branch and raise a pull request.
- Once the PR is merged, the updated TestDrive page will be automatically deployed to GitHub pages within a minute.

If the underlying version of .NET WASM has not changed since the last time the Test Drive page was published, you should only see three main files changed:
- The `BlazorTestDrive.dll` (and its compressed variants) which contains all the compiled project logic.
- The `TabularCsv.dll` (and its compressed variants) which contains the updated TabularCsv plugin
- The `blazor.boot.json` (and its compressed variants) which contains the WebAssembly startp logic.

[This commit](https://github.com/AquaticInformatics/tabular-field-data-plugin/commit/fa357bfbf2d8d0206d52f524660ef6815afc06df) is an example of a small published change, which included v21.4.13 of the plugin.

If the .NET WASM version was updated since the project was last published (eg. if you upgraded Visual Studio and that upgrad included a new .NET version), then you'll see a few more files changed.

[This commit](https://github.com/AquaticInformatics/tabular-field-data-plugin/commit/97e8c49f8a694ca2d88c92cc9d187cc5e308986d) includes that type of change, when the version of .NET was bump to v 6.0.8.

