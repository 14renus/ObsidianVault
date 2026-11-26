Tags: #rain #s2s
# Datasets

Sheerwater: s2s precip benchmark for east africa
- genevieve@rhizaresearch.org, https://rhizaresearch.org
- predict onset data of rainfall (how much rainfall over 11d and 8d) 
- application: suitable planting window (soil, rainfall)

# Benchmarking 

**ground truth**: ERA5, IMERG, (CHIRPS?), ghcn (ground station)
- ERA5 bias: slow dripping bias over time, rather than large-scale events

**baselines**: climatology, IFS ER (extended range)

metrics:
- MAE, CRPS - mm based
- capture what matters to farmers: dryspells and large rain spells
	- probability detection
	- brier score?
	- false alarm rate: small, medium, large rainfall events


# Questions

unsolved:
- how does ground station scarcity impact global data products such as IMERG?
	- share more federated data
