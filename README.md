# Introduction

This repository contains a generalized/public version of [Shelby County 9-1-1](https://shelbycounty911.org/)'s primary Extract Transform Load (ETL) workflow. The code can be found in the 'ETL_Public.fmw' file. This repository was created with Visual Studio 2022.

# Requirements

* FME 2025.1 or newer (older versions may work, but are not guaranteed to be compatible)
	* ...or equivalent in Esri Data Interoperability extension
* Source data layers:
	* Address Points (may be from multiple external sources)
	* Authoritative Road Centerlines
	* Authotitative boundary polygons (PSAP boundaries, ESZ, county, state, etc.)

## Highly Recommended

* Zip Code boundary layer or equivalent
* API access to USPS Address Validation service or equivalent
* Parcel data
* Elevation data (DEMs, etc.)

# Setup Instructions & Quick Start Guide

1. Clone or download this repository to your local machine
	* Alternatively, you can download the 'ETL_Public.fmw' file only if you do not need the rest of the Visual Studio solution structure
2. Open the 'ETL_Public.fmw' file in FME Workbench 2025.1 or newer
3. Update the workspace parameters to point to your local data sources and desired output locations
4. Review and adjust any transformers or logic as needed to fit your specific data and requirements, particularly in areas such as:
	* Schema imports and mappings
	* Road centerline matching criteria
	* Polygon feature extractions
	* Value mappings and domain values
5. Remove any logic that is not necessary for your specific use case to streamline performance (typically marked as 'Optional' in comments and bookmarks))
5. Set up any necessary API keys or credentials for external services (e.g., USPS Address Validation)
6. Test the workspace with a small subset of your data to ensure everything is functioning as expected
7. Save the workspace and run it with the entire dataset