This page documents all the configuration items available in the `xml-to-postgres` YAML format. It is expected that you'll have a separate config for each type of XML document that you'll be converting.

 * `name` &lt;string> [required]
Sets the name of the main SQL table for this dataset
 * `path` &lt;string> [required]
Sets the path to the repeating tag that contains the row entries
 * `file` &lt;string>
Sets the output filename for the main table; if not present the data will be sent to stdout
 * `skip` &lt;string>
Defines a sub-path to skip entirely (purely for performance reasons)
 * `cols` &lt;array of objects> [required]
Defines the columns for the main table
   * `name` &lt;string> [required]
     Sets the name of this column
   * `path` &lt;string> [required]
     Sets the path to the data for this column
   * `attr` &lt;string>
     Causes the data for this column to be taken from the named attribute rather than the text node of the element
   * `find` &lt;string>
     Sets a text string to find (and replace through the next field) in the data for this column
   * `repl` &lt;string>
     Sets the replacement string to be used with `find`
   * `conv` &lt;string>
     Enables a conversion function to be run on the data for this column; currently available functions are:
      * `xmltotext`
        Converts all child nodes to a single text column, including XML tags and attributes
      * `gmltoewkb`
        Interprets the data as GML and converts it into EWKB for fast importing into PostGIS ([WARNING experimental](https://github.com/bartnv/xml-to-postgres/wiki/GML-conversion))
   * `mult` &lt;boolean>
     Forces the use of multitype (e.g. MultiPolygon) with EWKB output (only relevant with conv: gmltoewkb)
   * `bbox` &lt;string>
     Limits the output features within the requested boundary box (format: "minx,miny maxx,maxy", only relevant with conv: gmltoewkb)
   * `cons` &lt;string>
     Enables a consolidation function to deal with repeating elements; currently available functions are:
      * `first`
        Takes the first occurrence (in XML document order) and ignores any others
      * `append`
        Concatenates all occurrences into a single string separated by commas
   * `incl` &lt;regex string>
     Filters the result set by a regex match on this column; a non-match will cause the entire row to be skipped
   * `excl` &lt;regex string>
     Filters the result set (after include above) by a regex match on this column; a match will cause the entire row to be skipped
   * `hide` &lt;boolean>
     Omits the column from the output; enable this to use a column with `incl`/`excl` but not include it in the output
   * `cols` &lt;array of objects>
     Defines this path as the start of a 'subtable', a nested set of columns that will be saved into a separate table with a one-to-many relationship to the parent table. The value of the first column of the parent table will be saved as the first column of the subtable, to be used as a foreign key. This set of columns can use any option documented above. The subtable column itself is required to have a `file` field, because the subtable output cannot be mixed with the main table.
