tags:: #climateemulation #ml  #foundationalML #vit #transformers #weather 
Reference: @nguyenClimaXFoundationModel2023

VIT
novel encoding and aggregation blocks

variable tokenization: treats each variable as image-like data, separate token
variable aggregation: cross-attention operation for each spatial position across all variables
# method
## pretrain

cmip6 (MPI-ESM, TaiESM, AWI-ESM, HAMMOZ, CMCC)
- predict future weather conditions given the current condition
- lead-time embedding
## finetune
- finetune a separate ClimaX model for each target variable at each lead time
	- all vars together --> good except for T2m
- separate lead times (not autoregressive)
# downstream tasks 
## global ERA5 
weather forecasting

## regional ERA5 (north america) 
weather forecasting

also, finetune to finer resolution
- by interpolating positional embedding
## s2s ERA5 
predict avg from leadtime to 2 weeks out

## climate projection

[[ClimateBench]] (diff input: 4 forcings) 
-  replace embedding input layers. and prediction heads
- input: history of the preceding ten years of the forcing factors 
- output: predictions for a particular year
## climate downscaling
CMIP6 and ERA5 : course to high res



