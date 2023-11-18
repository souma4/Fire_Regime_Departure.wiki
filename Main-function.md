# Main Function

This page documents the `calculate_fire_regime_and_departure()` function from the `fire-regime-departure.R` script. We also describe each helper function for the script at the bottom.

## Core functionality

This script calculates key fire-regime statistics and fire-regime departure from polygons and fire data that you provide. Additionally, it can loop through multiple polygons in parallel. You can also apply a filter for forest types to only assess forested areas.

### Workflow

First our 

### Inputs

- bps_rast_path, #Path to your BPS raster  including the file name

- bps_csv_path, #Path to your BPS csv including the file name

- fire_path_folder, #Path to a folder of all fires, each within a folder for the year they occured

- mask_polygon_path, # Path to your vector (shapefile), including file name, of every area you want to analyze. You can also put an SF or spatVect object because vectors usually require some cleaning before analysis

- fire_polygon_path, #Path to your vector of fire perimeters including file name. Fire perimeters MUST include Event_ID and Fire_Year

- output_path, #The folder you want outputs to be

- display_name, #The column in your mask_polygon vector that you want to use for naming each area

- vectorOutputName,

- write_year_raster_out = F, # if true, writes yearly fires out to a created folder (output_path/mask_name/fires/...) IF no other fires exist or 

- write_year_raster_overwrite = T if FALSE, doesn't write rasters

- write_year_raster_overwrite = F, #if true forces the writing of yearly fire rasters for each landscape

- forestFilter = NULL, #a filter for forested areas. if you want to filter to forested areas, put a binary nonforest/forest spatRast here

- normalize_plots = F, #If you want plots that are normalized by historical mean and variance

- n.cores = 1, #number of cores you want to use for parallel computing. Defaults to non-parallel. This should NEVER be more than half of the logical processors on your device

- p.area = 0.001, #proportion of each landscape you want to sample

- n.iter = 100, #number of simulations to perform for each landscape

- contemporary4historical = F, #niche use. Uses contemporary fires to estimate historical fire severity. IE "If it burned today, what would it have burned like in the past". use with caution

- ndvi_threshold = NA, #positive number to indicate which prefire NDVI you want to use to filter for pixels that burned in forest. Make sure your fire path folders contain pre_ndvi with the CBI_bc.tif files

- buffer_tune = -150, #number to indicate a buffer around fire perims. We default to -150 to remove the outher 150 meters from fire perimeters (to asses the "core" of fires). Units are in meters

- colors2 = RColorBrewer::brewer.pal(5, "RdYlBu")[c(5,2)], # colors for historical and contemporary comparative plots. Blue and Orange by default

- n.lines = 30, #number of simulations to show in comparative plots. VERY RAM INTENSIVE

- alpha.lines = .15, #Transparency of the lines from n.lines. I recommend something that allows rare events to look faded, but common event to look bold

- write_individual_gz = FALSE #DONT MAKE THIS TRUE RIGHT NOW. CURRENT IMPLEMENTATION WRITES MASSIVE COMPRESSED RDATA (GZ) FILES AND WILL FILL YOUR HARDDRIVE WITH CLUTTER. Intent is to write the data indivudally for areas so you can load in only that landscapes data.

First the code

## Module Descriptions