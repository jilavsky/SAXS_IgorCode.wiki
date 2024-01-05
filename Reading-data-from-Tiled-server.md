# Reading data from Tiled server - quick notes

Tiled server (https://blueskyproject.io/tiled/, https://github.com/bluesky/tiled) is used at APS for BlueSky (https://github.com/bluesky/bluesky) data storage and access. Igor Pro (IP) USAXS code (Indra) communicates with the Tiled server and extracts the scan data to plot them for user. Current version (1/2024) contains GUI and is limited to USAXS specific types of scans. Extending the code is possible, even though difficult to imagine for very generic case... 

The communication is done using custom URL commands to web server which returns json package. The json package is downloaded by IP and parsed in memory to extract useful data. Creating these custom URL is non trivial and it is Tiled version dependent. Documentation for Tiled is available, but large and challenge to read for non expert. Here are notes needed to understand the IP code in Indra (USAXS data reduction tool).   

## Server access

Currently, Tiled server is running on computer usaxscontrol and is limited to use unencrypted protocol (http:). Therefore, it is limited to access inside APS or using vpn, this server cannot be accessed from outside APS. Tiled is currently running on port 8020, this can be changed in Tiled configuration. 

### Code: 

all commands start with http://usaxscontrol.xray.aps.anl.gov:8020/api/v1/... 

## Data types available

Tiled provides access through few "endpoints" from which one can get different data. 

1. endpoint "/search" provides access to metadata, optionally filtered. This way we can get basically everything else, than data themselves. 
2. endpoint "/node/full" provides access to data, optionally filtered.   

### Code : 

append to command /search or /node/full



