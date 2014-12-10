The file formats section of the library are really just a couple of helper classes for a couple of types. These include:

* Delimited files (CSV, TSV, etc).
* Fixed length files
* RSS feeds
* Excel documents
* INI
* VCalendar
* VCard

They're pretty basic and more useful in low key situations. In order to use the various file formats, you would do the following:

    Utilities.IO.FileFormats.Delimited.Delimited TestObject = new Utilities.IO.FileFormats.Delimited.Delimited("Year,Make,Model,Length\r\n1997,Ford,E350,2.34\r\n2000,Mercury,Cougar,2.38");

This in turn will parse the data. Note that for the Delimited class, it will automatically attempt to detect the separator used within the content and parse it based on that. So if instead of commas, you used tabs, it should detect that and parse appropriately.

Many of the file types have implicit conversions set up. Delimited will automatically convert from a DataTable or string. It will also convert to a string implicitly but has a function to go back to a DataTable, INI will convert to an XML string, etc.