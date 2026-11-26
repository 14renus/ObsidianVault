**Control Simulation:** Run with baseline climatological ocean temperatures. (12 repating SST+SIC)

**patch perturbations**: SST is perturbed in specific spatial "patches"

**Linear Response Construction:** By mapping the atmospheric reaction to individual regional patches, scientists reconstruct a "Green’s Function" matrix.
- Each column of the Green’s Function matrix $G$ represents the global atmospheric response to warming just **one** specific patch
- each row represents how a specific geographic grid cell (or scalar metric, like global mean cloud feedback) reacts to warming across each of the different patches.
- aggregate the response using simple matrix multiplication (linear summation):