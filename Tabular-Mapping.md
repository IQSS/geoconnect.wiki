## I. What is tabular mapping?

[Dataverse](https://dataverse.harvard.edu/) tabular files containing geospatial information*  may be mapped via the publicly available [WorldMap application](http://worldmap.harvard.edu/) maintained by [Harvard University's Center for Geographic Analysis](http://gis.harvard.edu/).
  - * Examples of geospatial information include latitude/longitude coordinates, census tracts, zip codes, Boston election wards, etc

## II. How does a Dataverse file become "mappable"?

Three conditions must be met for a Dataverse file to become mappable:

### A.  The Dataverse identifies a file as being tabular
[[https://github.com/IQSS/geoconnect/blob/master/docs/images/1-tabular-data.png|tabular]]
### B.  As a user, add a "Geospatial" Tag for the file
[[https://github.com/IQSS/geoconnect/blob/master/docs/images/2-geospatial-tag.png|geospatial tag]]
### C. At this point, a "Map Data" button appears.  
[[https://github.com/IQSS/geoconnect/blob/master/docs/images/3-map-data.png|3 publish]]

## Making the map (clicking "Map Data")

### Latitude/Longitude

If your tabular file contains latitude and longitude columns, they may be directly mapped

### Other Geospatial Identifiers (census tracts, zip codes, Boston election wards, etc)

To make a map, these two things are joined together:

1. Geospatial column(s) from your Dataverse tabular file
  -  e.g., Dataverse tabular file has a census tract column
1. WorldMap "target layer" that contains the same geospatial information
  - The WorldMap has a "target layer" containing census tract

Below are screen shots illustrating this mapping process:

### A. Once "Map Data" is pressed, the user is brought to the following page:

[[https://github.com/IQSS/geoconnect/blob/master/docs/images/tab-1-geoconnect.png|geoconnect]]

### B. Choose a **Geospatial Data Type**  

[[https://github.com/IQSS/geoconnect/blob/master/docs/images/tab-2-type.png|type]]

### C. Choose from the list of **WorldMap Layers** available for the chosen **Geospatial Data Type**

[[https://github.com/IQSS/geoconnect/blob/master/docs/images/tab-3-layers.png|layer]]

### D. Choose a column to match the WorldMap layer

[[https://github.com/IQSS/geoconnect/blob/master/docs/images/tab-4-choose-col.png|choose column]]

### E. Submit the data for mapping!

[[https://github.com/IQSS/geoconnect/blob/master/docs/images/tab-5-submit-info.png|submit]]

### F. View Results.  This example shows a map as well as an error that one of the rows did ~not~ map

[[https://github.com/IQSS/geoconnect/blob/master/docs/images/tab-6-map-made.png|view map]]



 