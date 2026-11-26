#weather 
Stephan Rasp
7 Jul 2025

subseasonal: 2-6 weeks
seasonal: 1-6 weeks

# sources of predictability

dealing with chaotic system
eventually lose predicatability
but some processes are slower than others

atmosphere - loses predicability after 2 week time range
- so then need other sources for predictability: 
	- sub: ocean interactions (MJO), stratosphere, soil moisture, cryosphere
	- seasonal: ocean interactions (ENSO), stratosphere

ACC vs. week:
atmosphere is the most predicable
the rest after land are just above baseline
![[Pasted image 20250707164312.png]]

## MJO

blob of convection across the Pacific
repeats on 1-2 month scale
reasonably predictable

don't care about MJO specifically but -->

there are statistically correlations between MJO phase and other events in the world
- mostly in the tropics, inc skill
## forecasts of opportunity
level of predicability varies significantly - eg. when MJO is present
predict when you can predict 

** average skill might hide these events
- maybe sometimes get 5% inc in skill overall


# prediction methods for s2s

1. couple with dynamical models (coupled ocean model
	- ocean can influence atmos, ocean 
	- eg. IFS ER (=extended range)
2. multi-model ensemble
	- each models not so great (unlike medium weather where ECMWF is the best)
	- take all models, weight models, post process
3. purely statistical
	- usually simple regression for single predictand (eg. MJO, avg temp over Europ)
	- limited bc uni variate

## IFS ER

before: every Mon, Thurs
mid-2023 : init daily

use ENS then run 46 days at lower res km (36km)
new: init with lower km

51 ensembles (new 101 members)

iteractive ocean: have physics based ocean model
- integrate at same time and influence each other

# reforcasts
raw values have huge bias
bias depends on season (toy), region (lat/lon), model version

strategies
- for each forecast, run reforcast for same day of year for last 20 yrs

evaluate how well a model performs in predicting past events
can then use statistical method to current forecast
# current skill  (dynamical models)
looking at BSS (briar skill score)
pretty much only in tropics > 0.2 
practically none for precip

for many downstream use cases
- qualitative use case (ie. for agriculture, someone looking at it and decides)
- not super useful

# AI for s2s
WMO S2S AI challenge
- tercile prob for 2 week avgs (weeks 3+4 and weeks 5+6)
- winner: 
	- directly optimize RPS loss 
	- some conv
	- blend 3 outputs of physical models
- rasp analyzed winner output 
	- anomaly (liklihood above climatology) for forecast vs gt
	- model predicts close to climatology

FuXI
- just less negative than IFS

AIFS-CRPS (ENS)
- standard medium range rolled out 6 weeks
- somewhat promising


