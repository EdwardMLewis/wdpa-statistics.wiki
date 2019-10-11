# XXXX ( insert Name): an set of analytical tools for the World Database of Protected Areas

This document is to guide you through the usage of XXXX, a set of analytical tools developed to create geospatial products and statistics on the [World Database of Protected Areas](https://www.protectedplanet.net/).

***

Author: Ed Lewis
Supervisor: Yichuan Shi

***

## Index
(Insert Index)

***

### Background
The WDPA team have been running analyses on the WDPA for years. Until 2014 this were infrequent, entirely manual and extremely resource intensive. Between 2014 and 2019 the analyses were automated using Esri Modelbuilder, evolving to be run in ArcGIS Pro and at a monthly interval. From 2019 it was decided to transition away from Modelbuilder into a purely python environment. There were three major reasons for this: 1) the workflow needed to be automated to a degree beyond Modelbuilder's capabilties, 2) the model was so big that it was becoming sluggish to edit in Pro and 3) the workflow and model itself needed be more publicly available, documented and editable online. It is hoped that from early 2020 all monthly analytical components of the WDPA are run via python scripts, stored in this public,  centralised and regularly updated repo. 
***

### Installation requirements
This script does not need to be run in ArcGIS software but will be run in ArcGIS Pro by UNEP-WCMC staff.
***

### A description of the tool's inputs
This tool has (n) inputs:
1. WDPA Public point
2. WDPA Restricted point (CHN)
3. WDPA Public polygon
4. WDPA Restricted polygon (CHN)
5. WDPA Restricted polygon (CDDA)
6. WDPA Restricted polygon (SHN)
7. PAME sites
8. Baselayer (WVS-EEZ....)
9. Baselayer tabular (WVS-EEZ...dbf format)
10. ...

***
### How XXXX works
Fundamentally, the tool can be divided into 7 major steps:
1. Preparing the WDPA for analysis;
2. Geoprocessing the entire WDPA;
3. Geoprocessing the entire WDPA on a country by country basis;
4. Geoprocessing sites in the WDPA with a PAME assessment;
5. Creating summary statistics on the entire WDPA;
6. Creating summary statistics on the entire WDPA on a country by country basis;
7. Creating summary statistics on sites in the WDPA with a PAME assessment.

There is currently duplication amongst these tasks, but as described below, there is a reason for this.

#### Step 1: Prepare the WDPA
In all WDPA analyses we remove certain sites. These are sites with a STATUS of 'Proposed' or 'Not Reported', sites with  DESIG_ENG of 'UNESCO Man and Biosphere Reserve' and points without a REP_AREA value above 0. For STATUS sites, the reason is evidently that they are do not certainly protect the areas they cover. UNESCO MAB sites are removed as they have a three-tiered nesting structure, only the innermost of which is considered 'protected'. The sites in the WDPA do not yet specify which tier they are. Points with no REP_AREA are automatically removed in the buffering process.

The model begins by merging all the WDPA polygon inputs together and the WDPA point inputs together.
These two merged files are then geometrically repaired.
The repaired feature classes (fc) are then filtered to remove the sites listed above.
The filtered points are then geodesically buffered in accordance to their REP_AREA values.
The buffered points are then merged to the filtered polygons to create one definitive protected area fc 'PolyBuffpnt'.

***
### Installing and using XXXX in ArcGIS Pro

***
### Troubleshooting common errors

***
### Exploring the outputs

***