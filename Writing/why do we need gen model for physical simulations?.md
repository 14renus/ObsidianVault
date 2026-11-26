5 August 2026

model uncertainty:
- capacity to learn complex dynamics
- ie. limited training data, architecture

the data itself has uncertainty/errors:
- numerical error (solver/computer)
- discretization error from solver?

uncertainty in init condition: discrete/downsampled init state
- one-to-many plausible future states
- unresolved interactions at small scales

the ml task itself is uncertain:
- how many input states needed to know the future state? is this n markov chain a simplification?

indication:
- det model produces blurry state  --> because mean of distribution of future states not actual physical state


From intro of 'PROBABILISTIC RETROFITTING OF LEARNED SIMULATORS':  
While this deterministic paradigm is effective in stable, fully observed regimes, it is fundamentally ill-suited for the  
complex scenarios described above. This limitation is particularly acute for neural network surrogates, which typically operate at coarser spatiotemporal resolutions than classical numerical solvers, thereby exacerbating the impact of unresolved scales. In systems characterised by chaos and partial observability, a single deterministic prediction cannot capture the true distribution of plausible future states, often leading to physically inconsistent rollouts that fail to account for inherent uncertainty



also maybe gen model is robust to perturbations in the init state because it generates distribution of plausible states?