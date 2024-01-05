# Reading data from Tiled server - quick notes

Tiled server (https://blueskyproject.io/tiled/, https://github.com/bluesky/tiled) is used at APS for BlueSky (https://github.com/bluesky/bluesky) data storage and access. Igor Pro (IP) USAXS code (Indra) communicates with the Tiled server and extracts the scan data to plot them for user. Current version (1/2024) contains GUI and is limited to USAXS specific types of scans. Extending the code is possible, even though difficult to imagine for very generic case... 

The communication is done using custom URL commands to web server which returns json package. The json package is downloaded by IP and parsed in memory to extract useful data. Creating these custom URL is non trivial and it is Tiled version dependent. Documentation for Tiled is available, but large and challenge to read for non expert. Here are notes needed to understand the IP code in Indra (USAXS data reduction tool).   

To figure out what is happening, one needs to build the URLs and test using web browser. Error messages echoed on the web page are actually useful. Also, Igor can download and print ASCII of FORMATTED json which can be placed in editor (BBedit, web browser) and and studied for the structure. 

## Server access

Currently, Tiled server is running on computer usaxscontrol and is limited to use unencrypted protocol (http:). Therefore, it is limited to access inside APS or using vpn, this server cannot be accessed from outside APS. Tiled is currently running on port 8020, this can be changed in Tiled configuration. 

### Code: 

all commands start with _http://usaxscontrol.xray.aps.anl.gov:8020/api/v1/_ 

## Data types available

Tiled provides access through few "endpoints" from which one can get different data. 

1. endpoint "/search" provides access to metadata, optionally filtered. This way we can get basically everything else, than data themselves. 
2. endpoint "/node/full" provides access to data, optionally filtered.   
3. endpoint "/array/full" provides single array of data. 

### Code : 

append to command **search** or **node/full** or **array/full** so by now we have for example _http://usaxscontrol.xray.aps.anl.gov:8020/api/v1/search/_

## Next is catalog used

for example "idb_usaxs_retired_2023-12-05" which is currently available on the server. 

### Code: 

append **idb_usaxs_retired_2023-12-05** so now we have _http://usaxscontrol.xray.aps.anl.gov:8020/api/v1/search/idb_usaxs_retired_2023-12-05/_

## Data selection

Now we need to select which data we want. We have at least two choices:

1. We want specific data set, which is identified by its UUID, e.g. **f8c83910-4adb-4207-a465-9ff0ff0e9cd2** - these are scan identifiers used by BlueSky. 
2. We want multiple data sets, which we can identify for example by range of dates/times/other metadata matches. BlueSky is using Python time (very large number in seconds). Note: Igor provides different time, so there is conversion (offset). 

### Code:

Case 1 is simple, append the **UUID/primary/data** : _http://usaxscontrol.xray.aps.anl.gov:8020/api/v1/search/f8c83910-4adb-4207-a465-9ff0ff0e9cd2/primary/data_   

Case 2 has syntax: **?page[offset]=0&filter[time_range][condition][since]=FROM_START_TIME&filter[time_range][condition][until]=BEFORE_END_TIME&sort=time&filter[eq][condition][key]=plan_name&filter[eq][condition][value]="tune_a2rp"** 
for example: 
_http://usaxscontrol.xray.aps.anl.gov:8020/api/v1/search/idb_usaxs_retired_2023-12-05?page[offset]=0&page[limit]=250&filter[time_range][condition][since]=1678341600&filter[time_range][condition][until]=1678413600&filter[eq][condition][key]=plan_name&filter[eq][condition][value]="tune_a2rp"&filter[time_range][condition][timezone]=US/Central&sort=time_

Explanation:
1. **?page[offset]=0&&page[limit]=250** - start from first data set and include values for up to first 250 data sets. Tiled has some limit on number of data which can be included in a single document, so downloading in multiple chunks of known length makes it easier to download all. My code keep downloading 250 sets until resulting number is <250, then it ends. 
2. **&filter[time_range][condition][since]=1678341600&filter[time_range][condition][until]=1678413600**  - this is time range. 24 hours in this case. 
3. **&filter[eq][condition][key]=plan_name&filter[eq][condition][value]="tune_a2rp"** - include ONLY data sets for which metadata field "plan_name" is equal "tune_a2rp" . Not sure how this would work if the key name would not be unique in metadata of the dat set.  
4. **&filter[time_range][condition][timezone]=US/Central** - use Central time zone (default is UTC which is bit confusing for users...)
5. **&sort=time** - return sorted by time.

## Data format

To get json data format, we need to add ?format=json

### Code:

Append **?format=json** so we now have:    

_http://usaxscontrol.xray.aps.anl.gov:8020/api/v1/search/f8c83910-4adb-4207-a465-9ff0ff0e9cd2/primary/?format=json_   -   which returns json which contains all metadata, but no data.

_http://usaxscontrol.xray.aps.anl.gov:8020/api/v1/array/full/f8c83910-4adb-4207-a465-9ff0ff0e9cd2/primary/data/a_stage_r?format=json_         -   which returns json which contains 1D data for a_stage_r axis during the scan. If we wants to use this, we need to download each 1D array separately. 

_http://usaxscontrol.xray.aps.anl.gov:8020/api/v1/node/full/f8c83910-4adb-4207-a465-9ff0ff0e9cd2/primary/?format=json_         -   which returns (in our USAXS specific case) json which contains 4 arrays of 1D data, first is detector, second is scanned axis position, third is time per point.

## Reducing the amount of data 1 : null unused fields.

To reduce the amount of data, we can tell Tiled which fields to keep: 
**&fields=metadata** will null all other fields but metadata. It seems to be possible to include only specific high level blocks, not lower levels. Gets complicated, but messages on web page are actually informative.   
**&omit_links=true** will null links to data (see what is returned in editor to understand). 

 





