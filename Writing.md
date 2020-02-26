## Summary

To create a CSV file, there are 7 basic steps
1. Add the CsvConverter NuGet package to your project
1. Create a class
1. Optional: Attribute the class with the [CsvConverter] attribute if the column names should be different from the class property names.  You can also control the order the columns are written by using the ONE based ColumnIndex as well.
1. Instantiate the CsvWriterService class
1. Optional: Set configuration settings on the CsvWriterService instance (see Configuration property)
1. Add CsvConverter namespace to your using statements.
1. Call WriteRecord() for each row you want to write in the CSV file. 

## Examples
- [Simple Example 1](Writing-Simple-Example-1) - In this simple example, the header will match the property names.
- [Simple Example 2](Writing-Simple-Example-2) - In this simple example, we will control the order of the CSV columns.