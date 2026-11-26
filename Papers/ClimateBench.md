
# overview
only one climate model NorESM2-LM 
## target
chosen test scenario—ssp245

1. annual mean global distributions of temperature (T)
2. diurnal temperature range (DTR)
	- annual mean of the difference in daily maximum and minimum surface air temperatures
3. precipitation (PR)
4. 90th percentile of precipitation (PR90)
	1. 90th percentile of the daily precipitation in each year

annual mean baseline values (from the full _piControl_ simulation) are subtracted
## input
 
 4 of the main anthropogenic forcing agents: CO2, SO2, black carbon (BC), methane (CH4)

preprocess: for some,  linearly interpolate 5 year to yearly values
area preserving interpolation to map input to same grid as model output
# experiments
adapting [[ClimaX]] to ClimateBench:
- retain only specific pre-trained weights
- temporal aggregation model
	- processed each year of the 10-year input sequence through tokenization, aggregation, and attention layers, followed by global average pooling over the spatial map and cross-attention across time
- linear attention head