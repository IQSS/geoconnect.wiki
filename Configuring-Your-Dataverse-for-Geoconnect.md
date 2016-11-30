(to do)
- diagram (from page one)

## Set-up Steps

### 1. Update the Dataverse settings table

Run these two SQL queries to allow mapping of Dataverse files and viewing of mapped files
```sql
INSERT into setting VALUES (':GeoconnectCreateEditMaps', 'true');
INSERT into setting VALUES (':GeoconnectViewMaps', 'true');
```

### 2. Update the geoconnect server url

 - Determine the Geoconnect service url
   -  As of 12/2016: ```http://geoconnect.datascience.iq.harvard.edu/```
 - Using the service url, run the following query (or similar if you're geoconnect url is different)

```sql
```

Run this SQL queries to allow mapping of Dataverse files and viewing of mapped files
  - update geoconnect server url  (move this to settings? e.g. settings didn't exist when geoconnect started)
  - contact Dataverse team to register Dataverse installation



```sql
INSERT into setting VALUES (':GeoconnectCreateEditMaps', 'true');
INSERT into setting VALUES (':GeoconnectViewMaps', 'true');
```

For testing

```sql
INSERT into setting VALUES (':GeoconnectDebug', 'true');
```