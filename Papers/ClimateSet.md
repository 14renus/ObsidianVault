@kaltenbornClimateSetLargeScaleClimate2023 

Links:: https://arxiv.org/pdf/2311.03721 
[[ClimaX]] [[ClimateBench]]

Tags:: #climateemulation

4/10/24
# Contributions

model results: sometimes ConvLSTM beats from-scratch Climax 
- testing and comparing ML models on just 1 climate model is not sufficient for finding which ML model is the “best” emulator; instead, ML models should be evaluated on a set of climate models to draw conclusions

# Definitions

- **Climate models** (ESM): based on physical parameters that describe the climate and Earth system
- **forcing scenarios**: e.g. varying greenhouse gas emissions.

# Dataset
- 36 climate models 

## inputs
Input4MIPs datasets --> Feng 2020 + Marle 2017
- supplement with historic open biomass burning emissions (Marle 2017)

emissions (Feng 2020)
- CO2, CH4, SO2, and Black Carbon (BC)

Emissions datasets usually contain 3 types of data
- format: all have time and spatial dimension, with added dimension for emission type
- raw
	- (1) “anthropogenic”  - has a sectors dimension (can be summed)
	- (2) “anthropogenic aircraft” - has a height level dimension (can be summed)
	- (3) “fire” - type of fire dimension
		- open burning: name in Future dataset (Feng 2020 )
		- biomass burning: name in Historical dataset (marle 2017)
- Preprocessed depending on fire model of climate model:
	- (1) anthropogenic fire emissions only (anthro-fires)
	- (2) all fire emission sources (all-fires)
	- (3) no fire emissions at all (no-fires)
## outputs
CMIP6 archive
- 1 ensemble (???)
- 2 variables: precip and temp

5 scenarios 
- 4 Shared Socioeconomic Pathway (SSP) scenarios
	- SSP1-2.6, SSP2-4.5, SSP3-7.0, and SSP5-8.5
	- 86 years  (2015 – 2100)
- 1 historical scenario
	- 165 years (1850 – 2014)

(did not include SSP1-1.9 – the lowest and most optimistic forcing scenario – because not all climate models include SSP1-1.9 and would have narrowed ClimateSet’s CMIP6 dataset significantly)


resolution
- monthly
- 250 km (lat 144, lon 96)

Pros:
- capture the multi-model uncertainty that is essential for informing policy making
- large training data for large-scale ML models

## Future
can be extended to include:
- more climate models
- different variables
- height levels (right now 1 height level for forcings)
- ensemble members
- scenarios (e.g. SSP1-1.9, SSP2-4.5-covid, SSP4-6.0) 
	- additional control (e.g. piControl) and CO2 scenarios (abrupt-4xCO2, 1pctCO2
- climate forcers (e.g. CO, H2, NH3)
- any other information made available from climate models on the CMIP6, data should be available on the Earth System Grid Federation (ESGF) server
## Previous work
- other datasets for weather (WeatherBench) and satellite (EarthNet2021)
- xmip: tools to make consistent climate data
- ClimateBench: 1 climate model
	- cons: limited in training data, multi-modal info/uncertainty

## Preprocessing

### checker
var names, file corruptness
resolutions
lat/lon structure
### raw processor
sync time axis
correct units
### resolution processor
tool: CDO

spatial + temporal
### structure processor
tool: xmip

lat lon structure
vertices
bounds
same names for vars and dimensions
correct units

# Models

Tasks: climate emulation/projection, climate data downscaling, and general prediction tasks.
extreme weather prediction in different warming scenarios, large ML climate models
## Previous work
lots of work to emulate 1 climate model

Climax: emulate multiple climate models
## Benchmark - climate emulation
goal: simulate the output of a climate model 

data:
- output:predict time-series of climate vars (e.g. temp, precip for 2015-2100)
- input: parallel time-series of climate forcer emission maps from 2015-2100
	- same input as the climate model

training task:
- right now:  sequence-to-sequence
	- (scenarios * years * months, variables, longitude, latitude)
- but can be: autoregressive

architectures 
- ConvLSTM/CNN-LSTM (from ClimateBench) (!!!)
	- seq application of CNN
- Gaussian Process regression (from ClimateBench)
- not RF (from ClimateBench)
- [[ClimaX]]
	- 
- ClimaX-F 
	- frozen
- U-Net (added) (!!!)
	- layers
		- encoder
		- decoder
		- output layer: conv to reduce num channels
	- pretrained backbone on climate projection [[(Orlova 2022) Beyond ensemble averages Leveraging climate model ensembles for subseasonal forecasting]]
		- which was pre-trained VGG11 encoder backbone on ImageNet (!!!)
	- modification: handle diff grid resolutions  (!!!)
		- zero-padding to the nearest image size (lat/lon) divisible by 32
		- output: adapted average pooling to restore og grid size
	- handle sequential data: Time Distributed Layer (!!!)

metric:
- latitude-weighted RMSE
### 1. single emulator
15 models separately

results
- U-Net beats climax, climax frozen, ConvLSTM
- ClimaX outperforms U-Net on most climate models after adapting its training regime further (warm-up period inc)
### 2. super emulator
 6 models together

inference: predict novel scenarios for each climate model that participated in training

results
- ConvLSTM (but ClimaX did not fully converge)
	-  better with smaller models like ConvLSTM and U-Net
- super emulator performance values are significantly worse than the single emulator results
### 3. generalization
use its weights, train on a climate model, finetune on NorESM2-LM and compared the results with a single emulator trained only on NorESM2-LM.

results
- U-Net performs better
	- either generalizes better
	- or performs well on NorESM2-LM in general (second table looks at diff)
- but ClimaX gets largest gain from single emulator --> finetuned emulator
## Future
- prediction task:  autoregressive
- extend dataset: 1 height level, 2 vars
- climate model weighting: weight the climate models to prevent over- and under-representation of some climate models or sub-models
	- Appendix E: similiaries of within/across climate model similarities
- ensemble (currently only deterministic)
- evaluation metrics should be extended and adapted for different climatic variables and task settings
- 

