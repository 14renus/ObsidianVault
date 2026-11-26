
# architecture
```
                  ┌─────────────────────────────────────────┐
                  │       NeuralGCM Architecture           │
                  └─────────────────────────────────────────┘
                                       │
                ┌──────────────────────┴──────────────────────┐
                ▼                                             ▼
  [ Differentiable DyCore ]                     [ Neural Physics Module ]
  Exact Navier-Stokes / Thermodynamics          Learned Subgrid Physics (Clouds, Rad, Friction)
                │                                             │
                ▼                                             ▼
      Tendency: (dX/dt)_dyn                         Tendency: (dX/dt)_nn
                │                                             │
                └──────────────────────┬──────────────────────┘
                                       ▼
                       Total Tendency = DyCore + Neural
                                       │
                                       ▼
                     [ Time Stepper (e.g., Leapfrog/RK) ] ──► X_{t+1}
```

