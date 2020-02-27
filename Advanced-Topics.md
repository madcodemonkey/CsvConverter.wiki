## What are converters and how do I use them?
Converters are used to convert a string to a type (e.g., int, decimal, etc.) or to convert a type to a string; thus, converters are used for reading and writing CSV files.  Even if you do not explicitly specify a converter, a default converter will be used based on a class property type.  There are a number of built in converters, but you are free to create your own if these don't suit your needs.

## How do converters work?
- [How do converters work when reading CSV files?](Advanced-Converters-reading)
- [How do converters work when writing CSV files?](Advanced-Converters-writing)
- [How do you use a string converter as a pre-processor?](Advanced-Converters-preprocessing)
- [How do you use a string converter as a post-processor?](Advanced-Converters-postprocessing)

## What built in converters come with the project?
- [CsvConverterPercentage](Advanced-Converters-CsvConverterPercentage)
- [CsvConverterStringReplaceTextEveryMatch](Advanced-Converters-CsvConverterStringReplaceTextEveryMatch)
- [CsvConverterStringReplaceTextExactMatch](Advanced-Converters-CsvConverterStringReplaceTextExactMatch)
- [CsvConverterStringTrimmer](Advanced-Converters-CsvConverterStringTrimmer)
- [CsvConverterStringReplaceNullOrWhiteSpaceWithNewValue](Advanced-Converters-CsvConverterStringReplaceNullOrWhiteSpaceWithNewValue)

## How do I create a custom converter?
- [How do you create a custom converter?](Advanced-Converters-custom)
- [How do you create a string converter?](Advanced-Converters-custom-string.md)
