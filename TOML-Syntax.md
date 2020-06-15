The format of the configuration description looks a bit like older Windows INI files, but is actually the [TOML format](https://github.com/toml-lang/toml/blob/master/README.md#example), but you don't really need to understand the inner workings of TOML. Instead you'll just need to read through the wiki examples and find something similar to your data and modify it from there.

The TOML syntax is quite forgiving and yet still concise. It is much easier for non-programmers to edit vs. more widely used formats like JSON or XML, which can both be quite finicky for humans.

The TOML files used by the Tabular CSV plugin have the following characteristics:
- A TOML file is a text file, encoded in UTF-8, so any modern language is supported.
- The file consists of `[named sections]` and `<property> = <value>` lines.
- The `<property> = <value>` lines apply to most recent `[named section]`.
- If no named section has been encountered yet, the `<property> = <value>` line applies to the default section.
- The default section for the Tabular CSV plugin is the [[Configuration]] object.
- Blank lines and whitespace are ignored.
- The `#` character starts a comment which extends to the end of the line.

The Tabular CSV adds some improvements on top of regular TOML, to make your integration even more robust:
- `<property>` names are case-insensitive.
- Most properties do not need to be referenced in the configuration at all. Only specify the columns you need to import.
