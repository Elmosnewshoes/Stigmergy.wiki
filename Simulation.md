# The Simulation

Simulation score parameters [ants/s]:
- **R[mm]**: minimal distance between food and nest
- **T[s]**: simulation duration
- **S[mm]**: total distance covered by all the ants in the simulation
- **Y[#ants]**: total ants returning to the nest carrying food
```python
 score = Y*R/(S*T)
```
