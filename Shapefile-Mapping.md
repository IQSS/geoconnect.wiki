## What is Shapefile Mapping?

Dataverse is capable mapping Shapefiles which are uploaded in ```.zip``` format.  Specifically, Dataverse recognizes a zipped Shapefile by:
  1. Examining the contents of ```.zip``` files
  1. Checking for the existence of these similarly named files with these 4 extensions: ```.shp```, ```.shx```, ```.dbf```, ```.prj```
  1. For example: 
    - User uploads ```bicycles.zip```
    - ```bicycles.zip``` contains the files ```bicycles.shp```, ```bicycles.shx```, ```bicycles.dbf```, ```bicycles.prj```
    - The Dataverse recognizes ```bicycles.zip``` being a "Shapefile as ZIP Archive"
     - Note: This still holds true even if bicycles.zip contains other files: both shapefile-related and non shapefile-related.