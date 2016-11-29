## What is tabular mapping?

[Dataverse](https://dataverse.harvard.edu/) tabular files containing geospatial information*  may be mapped via the publicly available [WorldMap platform](http://worldmap.harvard.edu/) maintained by [Harvard University's Center for Geographic Analysis](http://gis.harvard.edu/).
  - * Examples of geospatial information include latitude/longitude coordinates, census tracts, zip codes, Boston election wards, etc

## How does a Dataverse file become "mappable"?

Three conditions must be met for a Dataverse file to become mappable:

### 1.  The Dataverse identifies a file as being tabular
[[https://github.com/IQSS/geoconnect/blob/master/docs/images/1-tabular-data.png|tabular]]
### 2.  As a user, add a "Geospatial" Tag for the file
[[https://github.com/IQSS/geoconnect/blob/master/docs/images/2-geospatial-tag.png|geospatial tag]]
### 3. At this point, a "Map Data" button appears.  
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

### 1. Once "Map Data" is pressed, the user is brought to the following page:

[[https://github.com/IQSS/geoconnect/blob/master/docs/images/tab-1-geoconnect.png|geoconnect]]

### 2. Choose a **Geospatial Data Type**  

[[https://github.com/IQSS/geoconnect/blob/master/docs/images/tab-2-type.png|type]]

### 3. Choose from the list of **WorldMap Layers** available for the chosen **Geospatial Data Type**

[[https://github.com/IQSS/geoconnect/blob/master/docs/images/tab-3-layers.png|layer]]

### 4. Choose a column to match the WorldMap layer

[[https://github.com/IQSS/geoconnect/blob/master/docs/images/tab-4-choose-col.png|choose column]]

### 5. Submit the data for mapping!

[[https://github.com/IQSS/geoconnect/blob/master/docs/images/tab-5-submit-info.png|submit]]

### 6. View Results.  

This example shows a map as well as an error that one of the rows did __not__ map

[[https://github.com/IQSS/geoconnect/blob/master/docs/images/tab-6-map-made.png|view map]]

## What happens when a map is created?

Once a map is created:
  - It exists on the [WorldMap platform](http://worldmap.harvard.edu/) and may be viewed there--with all of the WorldMap capabilities
  - Dataverse will contain a preview of the map and links to the larger version on WorldMap

### Styling the Map

At this point, you may either return to the Dataverse or "Style the Map" based on applying Classification methods.

### Removing the map

The map may be deleted at any time.  If you are on Dataverse, click "Map Data" and click the "Delete Map" button on the lower right:

This completely removes the map and underlying data from the WorldMap platform.


 