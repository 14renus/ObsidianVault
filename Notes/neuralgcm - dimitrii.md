composable fashion

# [[NeuralGCM]]

dynamical core : some very understood params
- fluid dynamics + thermo dynamics

jax dynamical core
- idea: backprop thru core to nn - don't update params, but can
- 70-80% utilization on TPU (lots matrix multiplications)
- 50-100x speedup: 
- could get LLMs to convert 

physics semi empirical paramaterizations (still has some priors)
- replace with NN: hope it will do the localisation
	- learn to be better at coarser space/time --> substantial time savings 
- causal structure: condition on certain vars only

backprop
- supervise loss on 6h, but many steps from nn, and even more steps from dycore

diff ways to embed physical priors:
- in ERA5
- pretrain on simulations
- hybrid models

forcing
- condition on historical sst/sic

stability:
- inc resolution --> more unstable

why not good skill on high atmosphere
- loss weight
- normalization is catastrophic

# experiments 

next gen:
- more stratosphere levels
- dynamical core use diff cood systems 
	- before: sigma: terrain folllowing
	- after: hybrid: sigma then pressure
		- matters close to terrain but less higher

test: generate TC beyond train period
- 3 month spin up
- same freq but not in same space - good

test: skill over region
- trad model might not have opt for a certain region

test: ood generalization
- idea: add radiation scheme, remove from learning

obs operators: on t2m and wind
- query w elevation
- generalizable to other points
- crps noise injection: need to also 
- not precip yet

TODO; check
- checkpointing vs adjoint state method: to keep gradient in memory
- ace2 TC
- ngcm - precip, aimip paper

check:
- did we compute return periods on test period

questions:
- coupling exchange to get 1.5 days
- run atmo every 1 h, but ocean 24h? what is diff from before?