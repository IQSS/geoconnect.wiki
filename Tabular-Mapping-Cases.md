(DV = Dataverse)

### When mapping a tabular file GeoConnect sends the following information to WorldMap:
  1. DV Tabular file
  1. DV Tabular file column name for join
  1. JoinTarget id (JoinTarget objects in WorldMap include the join layer and the column to join on)
  1. DataverseInfo - metadata about the Dataverse file including the Dataverse, Dataset, file, description, name, etc.

### Once the information is received, the WorldMap (roughly) takes the following actions:
  1. Verifies that the JoinTarget exists
  1. Converts the tabular file into a new Postgres table.  (A Datatable object within WorldMap)
  1. Checks if the join columns on the new Postgres table and WorldMap layer are compatible
  1. Attempts a SQL join between the new Postgres table and the existing Layer

### In some cases, a Dataverse join will need formatting--most often in the case of adding leading zeros. 

For example:
  - The tabular file contains a 5-digit zip code columm, but the leading leading zeros have been lost.  
    - e.g. "2476" instead of "02476"
  - The WorldMap JoinTarget specifies zero-padding and a length of 5--for a 5-digit zip code

In the example above, before sending the file to Wol

The ser selects the "Zip Code" Data in the DV Tabular file column
verse ta a selected column such as Zip Code may have lost its leading zeroes.  In these cases, Geoconnect

|#|DV Tabular File - Column Type|WorldMap Layer - Column Type|Geoconnect Action Based on WorldMap Target Layer Info|
---|---|---|---|---
|1|Numeric|String, No Leading Zeros|Convert numeric to character--make it a string|
|2|Numeric|String, w/ Leading Zeros|Convert numeric to character, adding leading zeros to specified length|
|3|String|String|No Action|
|4|String|Numeric|__currently no action__|
