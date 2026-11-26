big question - how to assure ourselves that ML models can generalize on future unseen situations/trends
- my motivation: want to know to validate and motivate ML

# motivation
AI models coming out for climate
- when are these reliable
- what are good metrics

why separate AI-MIP?
- data requirements: input and output might be diff
	- right now output, subset (ie. atmospheric only)
- objectives
	- physical checks on AI models. -  that traditional models already encode
	- need to build trust in climate community

but experimental protocol  needs to be aligned with CMIP:
- to be comparable
- like how long to run for
## questions
if ml projects differ than GCM in future,
- why?
can they be advantageous? what capabilities can they add to
- answer certain questions
- better stats sampling?
# need to define
coupled? - with ocean, no such ML yet
- for now, AMIP
long term, into diff climate
- might be difficult if just trained on era5
- for now, next. 30 years
doesn't need to be highest res?
- usually ESM strategy to move towards high res
- accessible to academia (4.0 c from Chris bretherton? is pretty good)
- allow for greater sampling of variability
- but high res - stakeholder decisions

Amip eval:
- inter-annual variability
- trend
- mean
physical questions:
- does integrated water vapor follow CC? does global precipitation increase in accordance with theory?

protocol: to make input and output comparable
- what is train and test
# my questions:
fully coupled model vs just an ml emulator?
- does it mean hybrid

ECMWF:
- DestinE
- ml components for all 
- couple at the end
- 1.5 years

models to read:
- hybrid:https://github.com/tbeucler/HybridESM
- ace
- [[NeuralGCM]]
- 