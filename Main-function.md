# Main Function

This page documents the `calculate_fire_regime_and_departure()` function from the `fire-regime-departure.R` script. We also describe each helper function for the script at the bottom.

## Core functionality

This script calculates key fire-regime statistics and fire-regime departure from polygons and fire data that you provide. Additionally, it can loop through multiple polygons in parallel. You can also apply a filter for forest types to only assess forested areas. 

[analytical workflow]()

### Workflow

**PreWork**

First our script loads in BPS, the polygons, `forestfilter` (if provided). If you input a vector or sf object it will coerce it to a `terra::spatVect`. These datasets are all made to match the Coordinate Reference System of BPS. We then use the `display_name` argument to grab all the names for which we will loop through. We use this to get fire perimeters and analysis can be begin

We perform our analysis in parallel (if `n.cores` >1) across polygons associated with each `display_name`. The script creates a directory in your `output_path` for that polygon's `display_name`. We crop everything to that polygon, check if it has fires, if not, we do not analyze. If there are fires, the script checks if you want to write out each years fires. If so, we use `create_yearly_rasters()` if not, we just grab them from that polygons fire folder. Then we generate the valid cell numbers for sampling and simulations. Maps are created at this stage, before full analysis. 

**Analysis**

We initialize plots first, then we extract our samples. We use those samples to calculate basic statistics, then we directly `create_frequency_distributions()` and `create_severity_distributions()`. With those distributions, we then `emd_calculation()` to calculate the Earth Mover's Distance. We also calculate a normalized EMD. If we don't get any historical fires we drop the polygon from analysis (no historical fire), if we don't get valid normalization we simply assign NA. We then add our distributions to the plots up to `n.lines`.

**Post Processing**

We then calculate the median, min, max, and variances for all of our simulated statistics. We use those to calculate additional statistics that are relevant to fire-ecology ([see appendix 1]()). These are then combined into a dataframe, which is then appended to our original polygon dataset. From there we add some categorical labels (whether it's below/above 33<sup>rd</sup> and 66<sup>nd</sup> quantiles). We also assign a sign to our EMD values to characterize the net direction of fire-attribute change. This final object is written out as a .GPKG file in the !summaries folder within your `output_path`.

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


## Module Descriptions

- `calculate_percent_departures.R` contains two scripts [`calculate_pfrid()`](https://www.fs.usda.gov/research/treesearch/45476) and `calculate_percent_severity_departure()` (follows same logic as PFRID). they take fri and percent burned at high severity for contemporary and reference periods, then outputs a single departure value. These are both based on [Barrett, et al.](https://landfire.gov/frcc/documents/FRCC_Guidebook_2010_final.pdf)

- `create_frequency_distributions.R` contains two scripts. `create_frequency_distributions()` takes the outputs from `sample_pixels()` to create fire frequency distributions. These have a label assigned to them for easy stacking into plots. `normalize_frequency()` takes the the same inputs, then creates normalized frequencies. Outputs a list of 3 objects, `contemporary_freq` which is the raw contemporary frequency data with a label column. `historical_freq` which is the same but for historical data. `freq_dat` which is the combination of both, then summarized by dataset into contemporary and historical distributions

- `create_severity_distributions.R` contains two scripts. `create_severity_distributions()` takes the outputs from `sample_pixels()` and `create_frequency_distributions()` to generate fire severity distributions. `normalize_severity()` takes raw fire severity data, then normalizes. Outputs a list of 6 objects. `historical_sev` is raw severity data with data label. `contemporary_sev` is the same but of contemporary. `combined_sev` is the prior two binded by rows. `historical_sev_class`, `contemporary_sev_class` and `combined_sev_class` are the same data, but classified into low, mixed, high severity classes based on our thresholds

- `create_yearly-rasters.R` contains the function `create_yearly_rasters()` to generate and write out fire severity maps for each year at a location. It also filters fires by their pre-fire NDVI if you give that input. This is purely functional, you'll need to grab the written rasters from the folder you write them out to. and alternative is `create_rasters_in_memory()` which will create the rasters purely in memory, then return the completed raster stack.

- `EMD_functions.R` contains the functions `emd_Calculation()` and `create_distributions()`. `create_distributions()` takes raw fire frequency or fire severity distributions from `create_####_distributions()` and calculates the empirical mass functions. `emd_Calculation()` calculates the EMD between contemporary and historic distributions.

- `sample_pixels.R` contains the function `sample_pixels()`. This takes the results from `Sampling_scheme()` to focus down on that iterations sampled pixels. Outputs a list of  3 objects. `contemporary_sample_freq` are the sampled contemporary fire frequencies. `contemporary_sample_sev` is the same but for fire severities. `historical_sample` is the sampled BPS data.

- `sampling_scheme.R` contains the function `Sampling_scheme()`. This takes our reference areas information, and generates sampled cell numbers based on multiple criteria: within our polygon, on areas with valid fire-regimes, and forested if desired. Outputs a list of 6 objects. `freq_map` is a map of fire frequencies given the sampling scheme. `sample.size` is the number of pixels to draw. `srs` is a matrix of cell numbers for sampling later. `contemporary_subset_data_sev` are unique contemporary severities based on srs. `contemporary_subset_data_freq` is the same for frequencies. `historical_subset_data` is the same, but of BPS cells

- `simulation_functions.R` contains the functions `class_select()`, `Fire_sev()`, and `fire_freq_binom()`. `class_select()` performs two functions. the first takes a CBI value as an input, and classifies using our CBI Thresholds. The second functionality takes percentages of different fire severity classes (from BPS), then randomly assigns a fire severity class with weights based on the provided percentages. `Fire_sev()` takes a fire severity classification, then assigns a CBI value. `fire_freq_binom()` takes a vector of FRIs, then draws a random fire frequency for each FRI over our 35 year period.

