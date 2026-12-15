# Circular mixture autoregressive model

Repo structure:
```
.
├── README.md
└── code
    ├── fit.R               # fits the model to the datasets of one scenario
    ├── fun_estimation.R    # EM estimation (cmar, cmar.ms with multiple starts, cmar1 for K = 1)
    ├── fun_simulation.R    # simulates data from the model (sim.burst, sim.data)
    └── sim.R               # simulates the Monte Carlo datasets of one scenario

```