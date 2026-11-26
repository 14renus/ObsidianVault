emulation in general
causal climate emulation

her focus:
- cryosphere variables - not doing well
- in artic, antartica - suffering from diff types obs data, spare data
- rely heavily on numerical models - emulator is limited
- idea: use obs data to correct (data assimilation?)

goals
- move to emulate CMIP6
- interpolate between scenarios
- analyse with climate scientists/policy making


dataset python package:
- will be ready start of nov: internally
- public in jan
- climate set extension
- download ESGF, transformation based on CDO
climate emulation
- ML application


challenges:
- 1 to many mapping ??
- extend models 
	- diffusion by salva - ace emulator [[Spherical DYffusion - Probabilistic Emulation of a Global Climate Model with]]
	- other ppl can plug in other models
- improve performance - rn proof of concept
- metrics - could be another project in itself
- most relevant experiments for climate scientists
- climate model weighting
- different tasks ? like SSP interpolation
	- biodiversity setting - how changes over 100 years
	- forests?

graham role:
- add state of the art
- run exp
- analysis
- inference


tools:
- xmip
- CDO
- geoarches
