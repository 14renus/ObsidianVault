motivation: 
- don't retrain model for each type of extreme event, use same climate emulator
- don't need paired data
	- less risk of overfitting if small amount of data? @zhangAddingConditionalControl2023

## papers

@manshausenAccurateExtremeEvent2026  importance sampling with classifier guidance can improve uncertainty intervals
but won't improve probability estimate (vs ERA5)
- liklihood estimate is as good as model bias
- con: still quite expensive compared to just lots of unguided sampling

@ueyamaGuidedDiffusionSampling2026 : reduce precip on autoregressive GenCast by guiding with gradient of loss function (precip>threshold in a region)

## experiments 
compare with conditional model to prove appeal of better generalization (less overfitting) with posterior sampling

# radiative forcing?

energy balance due to emissions
classifier that quantifies energy inserted into atmo / ocean
- but actually its hard to quantify and there are a lot of sources: https://www.swsc-journal.org/articles/swsc/full_html/2017/01/swsc160018/swsc160018.html
classifier that predicts co2 emissions?
- but then why not just train conditional model --> to [[prevent overfitting on historical forcing (generalization to OOD)]] ?? to control guidance
## diff application: climate counterfactuals
"Guided probability estimates may also support new attribution-like experiments by comparing event likelihoods across different boundary conditions or climate states, when the diffusion emulator is trained on such different climates." [Manhaussen blog](https://developer.nvidia.com/blog/extreme-event-likelihoods-with-guided-generative-models/?linkId=100000430756417)

train on pre industrial + future SSTs
probability of extreme event with and without

other approaches:
- noise-to-noise training to output mean forced response directly (input: climate model output)


## extension: extreme events for climate emulation
RES @lancelinAIboostedRareEvent2026 : algorithm for importance sampling in autoregressive settings
- given score function to decide weight for continuing the autoregressive trajectory

but here score would have to be calculated from accumulation of multiple AR steps?

## diff domain: [[fire risk due to climate change]]
is 1.5 deg / daily enough? 
need to predict precipitation i think and diurnal seems important

## for sensitivity analysis on untrained conditions
@dobraSensitivityAnalysisClimate2025 
we can train a separate model  that uses a guiding variable y = G(X0), where G is an observation operator. Gradients with respect toy can then be pulled through the small guiding model. This method would allow calculations of gradients of anything with respect to anything, including variables not included in the original model for example CO2 concentrations, aerosol optical depths or ocean salinity

GFMIP [[Green’s Function Model Intercomparison Project]]

# other
we use this to calculate KL divergence of p,q ?