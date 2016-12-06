## What is Shapefile Mapping?

Dataverse is capable mapping Shapefiles which are uploaded in ```.zip``` format.  Specifically, Dataverse recognizes a zipped Shapefile by:
  1. Examining the contents of ```.zip``` files
  1. Checking for the existence of these similarly named files with these 4 extensions: ```.dbf```, ```.prj```, ```.shp```, ```.shx```

### Example

1. User uploads ```Community_Health_Centers.zip```
2. As soon as upload happens, *behind the scenes*, Dataverse unzips the file into:
```
Community_Health_Centers.dbf
Community_Health_Centers.prj
Community_Health_Centers.shp
Community_Health_Centers.shx
wfsrequest.txt
```
3. Dataverse repackages the components of the shapefile, leaving out non-zip pieces such as ```wfsrequest.txt```

![rezipped shapefile](https://github.com/IQSS/geoconnect/blob/3047-bug/docs/images/shp-example-rezip.png)

    - ```Community_Health_Centers.zip.zip``` contains the files ```bicycles.shp```, ```bicycles.shx```, ```bicycles.dbf```, ```bicycles.prj```
    - The Dataverse recognizes ```bicycles.zip``` being a "Shapefile as ZIP Archive"
     - Note: This still holds true even if bicycles.zip contains other files: both shapefile-related and non shapefile-related.