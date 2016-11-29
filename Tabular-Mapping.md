## What is tabular mapping?

[Dataverse](https://dataverse.harvard.edu/) tabular files containing geospatial information*  may be mapped using the open source [WorldMap](http://worldmap.harvard.edu/) software maintained by [Harvard University's Center for Geographic Analysis](http://gis.harvard.edu/).
  - * Examples of geospatial information include latitude/longitude coordinates, census tracts, zip codes, Boston election wards, etc

## How does a Dataverse file become "mappable"?

Three conditions must be met for a Dataverse file to become mappable:

1.  The Dataverse identifies a file as being tabular
[[https://github.com/IQSS/geoconnect/blob/master/docs/images/1-tabular-data.png|tabular]]
2.  As a user, add a "Geospatial" Tag
  - Once the this is done, a "Map Data" button appears but it isn't active until the next step. 
[[https://github.com/IQSS/geoconnect/blob/master/docs/images/2-geospatial-tag.png|geospatial tag]]
3.  The file is published.  
[[https://github.com/IQSS/geoconnect/blob/master/docs/images/3-map-data.png|3 publish]]

## Making a map

### Latitude/Longitude

If your tabular file contains latitude and longitude columns, they may be directly mapped

### Other Geospatial Identifiers (census tracts, zip codes, Boston election wards, etc)

To make a map, these two things are joined together:

1. Geospatial column(s) from your Dataverse tabular file
1. WorldMap "target layer" that contains the same geospatial information

Example:
  1. Dataverse tabular file has a census tract column
  1. The WorldMap has a "target layer" containing census tract

Below are screen shots illustrating this mapping process:


The WorldMap contains "target map layers" that may be j

 