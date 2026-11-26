Spoke at [[L'IA et les mathématiques pour la météorologie et la climatologie @ Collège de France 2025]]: [[Gencast and Graphcast by Rémi Lam]]

## 1:1  at Google
7 May 2025

Questions
- Representations
- Foundational models
- Physical constraints
- Next for weather
Notes
- Don't get bogged down w/ science yet - just go for it
- Hard part is convincing
	- Maybe multi-fidelity is the way to go, lightweight model with more heavy 
	- @yana does this mean hybrid models or something else?
- Hard part is ood and data - need to use future simulations
	- “observational record cannot inform us about unseen future scenarios” - ClimateBench
	- Functional generative models - next after diffusion bc not heavy sampling
What are functional generative models (FGM)
- Not like diffusion with intensive sampling steps
- Vary weights to generate ensemble output, loss on CRPS
- @guillaume is surprised it can handle joint distribution (multivariate output) vs. marginal (single var output)