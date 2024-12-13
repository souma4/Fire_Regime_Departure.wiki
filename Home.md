# Welcome to the Fire_Regime_Departure wiki.

This wiki contains information about the fire-regime departure calculation function.

## What is critical
1. Run all analyses in the Rproj environment to ensure file paths are correct.
2. A vector (e.g. shapefile) fire perimeter dataset with columns `Event_ID` and `Fire_Year`
3. have a folder for *all* fires you want to include in the following directory structure (replace example years and file names as needed)
```
fire_folder
|-1988
|-1999
|-...
|-2022
| |fire_event_id1_CBI_bc.tif
| |fire_event_id1_pre_ndvi.tif (if you want to use an NDVI threshold to remove nonforest pixels)
| |fire_event_id2_CBI_bc.tif
...
```

fire_event_id's should match to a Event_ID column in your fire-perimeter vector (e.g. shapefile) dataset and years should match with Fire_year. This code crops your fire perimeters to an area of interest, then uses that information to traverse the fire_folder, first by year, then by Event_ID_CBI_bc.tif. If you supply an NDVI threshold, this code will look for the same pattern, but `_CBI_bc.tif` will be replaced by `_pre_ndvi.tif` and the CBI raster will be masked by that NDVI threshold provided.

4. The user MUST ensure they have all the fires from their fire perimeter vector dataset in their fire folder, or else that area of interest will not be analyzed. I don't have implementation for log files, so you will not know which areas of interest were excluded. If you want to investigate, manually run the main fire-regime-departure code to create `stored_data`. That object contains a list of all areas of interest, the primary stats, a breakdown of common BPS types (not implemented on the front end right now), and if an error occurred, it will contain the error. I have built custom errors for the errors I've seen. When in doubt, post an issue for me to look at.

## Core information

[Main function](https://github.com/souma4/Fire_Regime_Departure/wiki/Main-function)

[Demo of the main function](https://htmlpreview.github.io/?https://github.com/souma4/Fire_Regime_Departure/blob/main/Demo/Cache-Gila-Aldo_demo/Cache_Gila_EMD_Demo.html)

[EMD description and technical demo](https://htmlpreview.github.io/?https://github.com/souma4/Fire_Regime_Departure/blob/main/Demo/EMD_Demo/EMD_Demo.html)
* NOTE: the demos are best viewed via a download rather than directly through the wiki links

## Developer tricks

1. Right now, the thresholds to harmonize fire severity classes to CBI are hard coded in `src/Modules/simulations/simulation_functions.R`. If you want to test threshold changes, you must modify that script and re-source all scripts (the sole source in my analysis scripts will do this).

2. Above, I mentioned “running the source code manually.” This is best done by copying and pasting the argument names from the main `fire-regime-departure` file into a simple R script, then setting all those variables with your inputs in the console. Then you can run the code in the main script line by line with no issues as you would with a more interactive script. `View(stored_data)` is where I find errors. 

## External links

[Title of paper]()

[data repository]()