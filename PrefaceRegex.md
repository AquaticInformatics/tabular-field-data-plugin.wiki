# Using .NET Regular Expressions to extract data from the preface area

Sometimes the preface area of the CSV contains text that you need to extract. Maybe the location identifier, or the party name, or the units of measure. The extracted value would be the same for every data row, but it still needs to be extracted.

This is what the **PrefaceRegex** source is used for.

In the Tabular CSV plugin, a regular expression is typically a string that starts and ends with a forward slash `/` and contains the regular expression pattern text in between the two slashes.

A [regular expression](https://en.wikipedia.org/wiki/Regular_expression) is a text pattern matching syntax that is common to many programming languages, including the .NET language used to write the Tabular CSV plugin.

```toml
# Capture the location from the preface area
Location = '/^Location:\s*(?<value>[^ ]*)\s*$/'
```

The syntax is very punctuation-heavy, often looking like a cat just walked over your keyboard, but the syntax is quite learnable and common enough that [a quick Google search](https://lmgtfy.com/?q=regular+expressions) can get you started.

The required part of any **PrefaceRegex** source is what is called a "[named capture group](http://regexstorm.net/tester?p=(%3f%3cword%3e%5cw%2b)&i=every+word+is+captured+in+a+named+group)" using the specific name "value".

This means your regular expression will have:
- Some pattern before the text you want to capture. This pattern may be completely empty
- The start of the named capture group called "value", which is these exact 9 characters: `(?<value>`
- The pattern to capture, which can be as complex as needed.
- The end of the named capture group, which is a single right parenthesis: `)`
- And optional pattern that follows the capture text

If your regular expression is missing a `(?<value>` capture group, the plugin will fail with an error message.

```
Configuration 'readings.toml' is invalid: 1 invalid column definition:
Location.PrefaceRegex='^Location: ': A named capture group is missing. Use something like: (?<value>PATTERN)
```

Consider this CSV, which has a 4-line preface area, a 1-line header area, and 2 data rows.

```csv
Location: LOC1
Parameter: TA (Air Temperature)
Unit: degC (Celcius degress)
Date: 2020-Jan-05
Time, Value
08:53, 12.5
13:45, 12.8
```

This configuration will parse the above CSV file:
```toml
# Parse many items from the 4-line preface using regular expressions
Location = '/^Location:\s*(?<value>[^ ]*)\s*$/'
Time = '/^Date: (?<value>.*)$/ | DateOnly | yyyy-MMM-d'

[[Times]]
ColumnHeader = 'Time'
Format = 'H:m'
Type = 'TimeOnly'

[Reading]
Value = '@Value'
ParameterId = '/^Parameter: (?<value>[^ ]*) \(/'
UnitId = '/^Unit:\s*(?<value>[^ ]*)\s+\(/'
```

Click [this link](http://regexstorm.net/tester?i=Location%3A%20LOC1%0AParameter%3A%20TA%20%28Air%20Temperature%29%0AUnit%3A%20degC%20%28Celcius%20degress%29%0ADate%3A%202020-Jan-05%0ATime%2C%20Value%0A08%3A53%2C%2012.5%0A13%3A45%2C%2012.8&o=im&p=%5EUnit%3A%5Cs%2a%28%3F%3Cvalue%3E%5B%5E%20%5D%2a%29%5Cs%2B%5C%28) to play with the inner workings of the `UnitId` regex on http://regexstorm.net, a great online regular expression testing tool.

### How to document your regular expressions

Regular expression are powerful, but they sure can be cryptic, especially if you didn't write the expression and you are just trying to understand it.

You can always add a comment in preceding line, but if the regular expression is complex, with lots of punctuation, that might not be enough.

Fortunately, .NET regular expressions support a common extension called the [IgnorePatternWhitespace option](https://docs.microsoft.com/en-us/dotnet/standard/base-types/regular-expression-options#ignore-white-space), which allows you to document your expression inside the pattern itself.

The Tabular plugin will enable this option when the `x` character follows the trailing slash `/`. When the `x` option is enabled, the `#` character can be used to add a comment.

The `x` option is best used in conjunction with a triple-quoted multiline literal TOML string.



```toml
# This is a regular expression without the IgnorePatternWhitespace option enabled
ParameterId = '/^Parameter: (?<value>[^ ]*) \(/'

# This is the same expression, with IgnorePatternWhitespace enabled, but still on a single line.
# Note how the blank spaces had to be changed to a \s pattern,
# This still is super cryptic and not very helpful.
ParameterId = '/^Parameter:\s(?<value>[^\s]*)\s\( # Wow I can add a comment here, but who cares?/x'

# Now let's use a multiline literal string with IgnorePatternWhitespace to better document this beast.
ParameterId = '''/

^           # Match the beginning of a line
Parameter:  # Followed by "Parameter:" label
\s          # Followed by a single space
(?<value>   # Start the "value" named capture group
  [^\s]     # Match every character except for a space
  *         # Match the previous expression zero-or-more times 
)           # End the named capture group
\s          # Followed by a single space
\(          # Followed by a left parenthesis

/x''' # The trailing slash and the IgnorePatternWhitespace option
```
Note: You almost never use a multiline basic string (with triple double-quotes) for a regular expression, because basic strings treat the backslash `\` as special, but so do regular expressions! You would need to use double backslashes `\\` everywhere inside a basic string, and regular expressions are cryptic enough without adding extra complexity!