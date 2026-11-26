con of diffusion
- expensive inference since many steps to denoise sample + autoregressive --> everything is sequential


contributions:
- any temporal resolution
	- conditioned on time
- parallelized inference (not autoregressive)
	- deterministic ODE solver
	- fixed noise input
