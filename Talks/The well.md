[[Lucas Meyer]]

# numerical simulations
talking about ones where known PDE underneath

forward problem: 
- paper showed predictability after certain years goes down --> prove 
- change slightly planet positions, 
inverse problem
- right params to explain observed phenomena
optimization:
- find optimal params
uncertainy quantification
- when change params, how changes simulation


equations: PDEs
on a geometry (ie. sphere of earth)
mesh: discretatization of equations

solver:
- can become specific to type of problem
- more tailored/more efficient

PDEs have multi parametric : params:
- physical coefficients
- initial conditions, boundary conditions
- numerical scheme parameters (eg. dt)

## why is it hard:
- engineering - parallelize
-  resources - run on large cluster
- time - running time, ensembles (ie w diff params)

# AI

## promise
- accelerate simulation - faster emulation
- automatic differentiation - find params in inverse problems
- now all clusters have GPUs 
	- reimpliment solvers (no AI) for acceleration already
	- tradeoff between accuracy vs faster mathematical methods
	- eg. c++ vs rust for numerical simulation for cast iron

## program

less generic:
PINNs
U-NET


FNO
Mesh graph net
message passing PDE solver

most generic:
MPP
Poseidon

# dataset
space resolution: million / billion points in industry vs. much smaller in this dataset
diff domains - bio, astrophyics, cfd

diff traj - diff ICs and diff params, same time stepping, same resolution

params as input: either
- give timestep window, model should also be able to solve inverse problem: find the params of PDE that would lead to this solution
- or give initial condution + parameters explicitly as input


# engineering 
file format
- HDF5 - common from numerical simulations
	- found that optimizing params in HDF5 for their file system was the best
- parquet - supported by Hugging Face
- zarr - google for ERA5


# benchmarks
test diff inductive biases - FNO, unet, etc

beyond:
- physical constraints - pos values
- long-term stability (ie gay-scott can reach stability with one chemical agent, which is easy for simulation but not for ML)
- inverse problems (Helmotz)
- super resolution (MHD - provided 2 res)

challenges:
- OOD generalization - want to respect physic laws
- transfer learning - simple PDEs (ie. linear)to more complex PDEs (nonlinear)
- what are scaling laws on physic sides (knowing physical simulations are computationally big)
- 

# metric

RMSE not good
- one pixel off --> double penalty

VRMSE
- normalized by variance of the field
	- variance over spatial (rather than globally over time)
	- eg. variance can change drastically over time : steady state vs not


Limitations:
- not always informative
- regular grids
- no measurement of acceleration vs accuracy




# online learning
active learning: choose trajectories on the fly that bring the most information

setting where maybe you have a pretrained model on the well and then want to finetune on certain domain