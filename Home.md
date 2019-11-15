Welcome to the Bio-AI_project wiki!

# Q Learning

## Eplison

The epsilon value is implemented to add exploration functionality to the algorithm. By adding randomness to the search space the algorithm may explore unknown territory instead of being greedy. This exploration capability is necessary in the mountain car environment to optimize the time used to reach the goal. 

## Q tables

Q-tables is saved in an external file after simulation to analyze the performance. This file is ~ 1gb if #episodes is 25 000 and every q-table is saved.