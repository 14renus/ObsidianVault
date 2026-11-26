https://www.nature.com/articles/s41558-024-02095-y

Tags:: #climateemulation #climate 

1. hybrid ESM
2. ML emulation - extreme even projections
3. detection and attribution of extreme events
4.  ML-enhanced climate model analysi of earth system

key challenges in ML
- uncertainty quantification
- explainability
- causal inference

# Hybrid
low-level parameterizations

atmosphere
- ie. cloud, aerosols

idea: can correct structural errors stemming from unresolved atmospheric processes
approach: data-driven ML parameterizations are learned from high-resolution climate model simulations, to augment existing coarse-resolution simulations.

advances:
- out-of-climate generalization --> 
	- symmetry, 
	- climate invariant ML incorporate physical knowledge)
	- transfer learning
- instabilities caused by interactions with the resolved dynamics of the parent model --> causality modeling
- disparities between offline skill and w/ parent model --> online learning


Note: Compared with the atmosphere or ocean, there is no equivalent to high-resolution, high-fidelity simulations for the land component (talking about traditional ESMs)
