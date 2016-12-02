## The WorldMap join target API endpoint 

The WorldMap supplies "target layers"--or JoinTargets that a tabular file may be mapped against.  

A JSON description of these CGA curated JoinTargets may be retrieved via API

  - **WorldMap** API endpoint: http://worldmap.harvard.edu/datatables/api/jointargets/
  - **Note**: Login required (may be any WorldMap account credentials via HTTP Basic Auth)

Example of JoinTarget informatoion  information:

```json
{
  "data":[
    {
      "layer":"geonode:census_tracts_2010_boston_6f6",
      "name":"Census Tracts, Boston (GEOID10: State+County+Tract)",
      "geocode_type_slug":"us-census-tract",
      "geocode_type":"US Census Tract",
      "attribute":{
        "attribute":"CT_ID_10",
        "type":"xsd:string"
      },
      "abstract":"As of the 2010 census, Boston, MA contains 7,288 city blocks [truncated for example]",
      "title":"Census Tracts 2010, Boston (BARI)",
      "expected_format":{
        "expected_zero_padded_length":-1,
        "is_zero_padded":false,
        "description":"Concatenation of state, county and tract for 2010 Census Tracts.  Reference: https://www.census.gov/geo/maps-data/data/tract_rel_layout.html\r\n\r\nNote:  Across the US, this can be a zero-padded \"string\" but the original Boston layer has this column as \"numeric\" ",
        "name":"2010 Census Boston GEOID10 (State+County+Tract)"
      },
      "year":2010,
      "id":28
    },
    {
      "layer":"geonode:addresses_2014_boston_1wr",
      "name":"Addresses, Boston",
      "geocode_type_slug":"boston-administrative-geography",
      "geocode_type":"Boston, Administrative Geography",
      "attribute":{
        "attribute":"LocationID",
        "type":"xsd:int"
      },
      "abstract":"Unique addresses present in the parcels data set, which itself is derived from [truncated for example]",
      "title":"Addresses 2015, Boston (BARI)",
      "expected_format":{
        "expected_zero_padded_length":-1,
        "is_zero_padded":false,
        "description":"Boston, Administrative Geography, Boston Address Location ID.  Example: 1, 2, 3...nearly 120000",
        "name":"Boston Address Location ID (integer)"
      },
      "year":2015,
      "id":18
    },
    {
      "layer":"geonode:bra_neighborhood_statistical_areas_2012__ug9",
      "name":"BRA Neighborhood Statistical Areas, Boston",
      "geocode_type_slug":"boston-administrative-geography",
      "geocode_type":"Boston, Administrative Geography",
      "attribute":{
        "attribute":"BOSNA_R_ID",
        "type":"xsd:double"
      },
      "abstract":"BRA Neighborhood Statistical Areas 2015, Boston. Provided by [truncated for example]",
      "title":"BRA Neighborhood Statistical Areas 2015, Boston (BARI)",
      "expected_format":{
        "expected_zero_padded_length":-1,
        "is_zero_padded":false,
        "description":"Boston, Administrative Geography, Boston BRA Neighborhood Statistical Area ID (integer).  Examples: 1, 2, 3, ... 68, 69",
        "name":"Boston BRA Neighborhood Statistical Area ID (integer)"
      },
      "year":2015,
      "id":17
    },
    {
      "layer":"geonode:bra_planning_districts_2015_boston_bari_rzx",
      "name":"BRA Planning Districts, Boston",
      "geocode_type_slug":"boston-administrative-geography",
      "geocode_type":"Boston, Administrative Geography",
      "attribute":{
        "attribute":"ID",
        "type":"xsd:double"
      },
      "abstract":"Boston Redevelopment Authority (BRA)  Planning Districts, Boston. Provided by the Boston Area Research Initiative (BARI) [truncated for example]",
      "title":"BRA Planning Districts 2015, Boston (BARI)",
      "expected_format":{
        "expected_zero_padded_length":-1,
        "is_zero_padded":false,
        "description":"Boston, Administrative Geography, BPA Planning District ID",
        "name":"Boston BRA Planning District ID (integer)"
      },
      "year":2015,
      "id":25
    },
    {
      "layer":"geonode:census_block_groups_2010_boston_bari_alv",
      "name":"Census Block Groups, Boston",
      "geocode_type_slug":"us-census-block-group",
      "geocode_type":"US Census Block Group",
      "attribute":{
        "attribute":"BG_ID_10",
        "type":"xsd:string"
      },
      "abstract":"Census Block Groups 2010, Boston (BARI)",
      "title":"Census Block Groups 2015, Boston (BARI)",
      "expected_format":{
        "expected_zero_padded_length":12,
        "is_zero_padded":true,
        "description":"Concatenation of state, county, tract, and block group for 2010 Census Block Groups. [truncated for example]",
        "name":"2010 Census Block Group (12-digit FIPS code)"
      },
      "year":2015,
      "id":29
    },
    {
      "layer":"geonode:census_blocks_2015_boston_c0n",
      "name":"Census Blocks, Boston",
      "geocode_type_slug":"us-census-block",
      "geocode_type":"US Census Block",
      "attribute":{
        "attribute":"Blk_ID_10",
        "type":"xsd:string"
      },
      "abstract":"As of the 2010 census, Boston, MA contains 7,288 city blocks, defined as any piece of land bounded by streets or water on all sides, and not divided by any streets or water. These are nested in 5[truncated for example]",
      "title":"Census Blocks 2015, Boston (BARI)",
      "expected_format":{
        "expected_zero_padded_length":15,
        "is_zero_padded":true,
        "description":"15-character code that is the concatenation of fields consisting of the following:\r\n<ul>\r\n<li>2-character state FIPS code</li>\r\n<li>3-character county FIPS code</li>\r\n<li>6-character census tract code</li>\r\n<li>4-character tabulation block code</li>\r\n</ul>\r\n\r\nreference: https://www.census.gov/geo/maps-data/data/baf_description.html",
        "name":"2010 Census Block (15-digit block id)"
      },
      "year":2015,
      "id":30
    }
  ],
  "success":true
}
```


## and how Geoconnect utilizes this info.