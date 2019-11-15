Welcome to the Bio-AI_project wiki!

# Q Learning

## Eplison

The epsilon value is implemented to add exploration functionality to the algorithm. By adding randomness to the search space the algorithm may explore unknown territory instead of being greedy. This exploration capability is not necessary in the mountain car environment due to its simplicity, but is necessary in more complex optimization search spaces. The best results in the mountain car environment is obtained without epsilon, and resulted in solving the problem after 300-400 episodes, and obtaining a stable q-table resulting in success approximately every time after 1000 episodes.