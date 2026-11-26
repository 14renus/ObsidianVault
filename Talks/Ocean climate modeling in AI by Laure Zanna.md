[[Laure Zanna]], NYU at [[L'IA et les mathématiques pour la météorologie et la climatologie @ Collège de France 2025]]

Tags:: #climate #ocean 

needs - multiscale (smart), computation (fast), generalization (robust)

numerical integration:
- governing equations
	- cannot be solved mathematically
- discretize
	- limited by res
	- more res, more equations to solve, more computation
- come up with closure/parameterization to model subscale processes
		- usually with lots of data


compare to 40 yr mean


ml challenges: hard to interpret

next:
- multi-scale
- multiple sources - simulations and observations

# full ML operator
Dheeshijth et al 2025 in review GRL, samudra

adcroft 2019: one of best ocean physics model
- SSH, u, v, T, S @ t -- solve PDE -- output next timestep

not just ML for closure but full PDE

data prep - filter on 1 degree, 5 day avg, 19 vert
ML - 3D autoregressive emulator ConvNext Unet
- input: use last 2 timestemps
- output: and learn rate of change - similar to how PDE is solved


???
to capture trend 
- add constraint or forcing??
but then cannot rollout stably


# pretrain on pre-industrial simulation
adam subel

pretraining (pre-industrial) and finetuning (on recent yrs) helps with generalization
lots of data helpful even if not perfect




not yet performing at subseasonal and seasonal
- boundary conditions are diff
- looong timescales of ocean are diff