

[Quick Statements](https://tools.wmflabs.org/wikidata-todo/quick_statements.php) (no longer supported)

[Quick Statements V2](https://tools.wmflabs.org/quickstatements/)

[Quick Statements help guide](https://www.wikidata.org/wiki/Help:QuickStatements)


Each statement must consist of an item, a property, and a value. A value can be another item, a string, a time, a location, or a quantity, depending on the property type.
* Items are always in the form Qxx.
* Properties in the form Pxx.
* Strings (including URLs, and numerical values of text fields, for example external-ID property values) must be in "double quotes". 
* Time values must be in format eg +1967-01-17T00:00:00Z/11, where /11 designates the precision. The precision is: 0 - billion years, 1 - hundred million years, ..., 6 - millennium, 7 - century, 8 - decade, 9 - year (default), 10 - month, 11 - day, 12 - hour, 13 - minute, 14 - second.

##Format your CSV
* The first row is a header describing how the columns are interpreted.

![Excel format](https://upload.wikimedia.org/wikipedia/commons/2/23/QuickStatements_-_V2_-_example_1_-_step_1.png)


`P1476    View in the Valley of the River Nairne, Chatham Islands, June 1840    P217    Print H43(5)        Q1064767    P195    Q758657    P276    Q758657    P973    http://www.aucklandmuseum.com/collections-research/collections/record/am_library-paintinganddrawings-1124`

Property | Subject/Value
---|---
`Title (P1476)`| _View in the Valley of the River Nairne, Chatham Islands, June 1840_ 
`inventory number (P217)`| _Print H43(5)_ 
`collection (P195)` |`Charles Heaphy (Q1064767)`
`location (P276)`| `Auckland War Memorial Museum (Q758657)`





