# Week 17

**Monte Carlo Tree Search (MCTS) is an algorithm used to solve games with high branching factors and incomplete information. MCTS is commonly employed to search for the best moves or strategies and has achieved significant success in many artificial intelligence domains, particularly in games like Go.**

**MCTS is based on random simulations and statistical information. It builds a search tree to simulate different possible trajectories of the game. It consists of four key steps:**

   * Selection: Starting from the root node, select child nodes according to a specific policy until reaching a leaf node or a terminal state.

   * Expansion: If the leaf node has unexplored actions, expand the node by adding one or more child nodes.

   * Simulation: Perform a simulated game from the new expanded node, typically using a random or heuristic policy.

   * Backpropagation: Update the statistical information of the nodes based on the simulation outcome, such as the number of wins and visits.

**By continuously repeating the selection, expansion, simulation, and backpropagation steps, MCTS converges towards the best moves or strategies in the search tree. Finally, based on the statistical information of the nodes, the algorithm can select the best move or formulate a strategy as nee**ded.
