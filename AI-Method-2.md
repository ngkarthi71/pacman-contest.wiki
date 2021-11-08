# AI Method 2 - Monte Carlo Tree Simulation

# Table of Contents
- [Governing Strategy Tree](#governing-strategy-tree)
  * [Motivation](#motivation)
  * [Application](#application)
  * [Trade-offs](#trade-offs)     
     - [Advantages](#advantages)
     - [Disadvantages](#disadvantages)
  * [Future improvements](#future-improvements)

## Governing Strategy Tree  
* Initially, a heuristic search algorithm is applied, and all the moves are taken into account along with the best and available ones. After that, heuristic functions are used with several weight values for all the actions.
The moves, along with the weights, are fed into the Monte Carlo Tree Simulation. Now, the algorithm will identify the required actions to be taken.
* The Pac-man starts from its initial position and considers the boundaries and the layout. It starts moving towards the center of the layout and stays at the center until an enemy enters the home area. 
* As it eats food, the defender will start chasing the opponent and kills it. Once again, there are no opponents in the home layout; hence the Pac-man will move towards the center and guard.

### Motivation  
MCTS is being employed to the Defence agent as it is a decision making process that cuts down the search space by using the heuristically guided sampling method. 

[Back to top](#table-of-contents)

### Application  
* MCTS can compete with the other good algorithms in playing the video games. It can also exceed human performance in real time games and aslo puzzles.
* Apart from gaming,It can also be used to forecast the outcomes for simulations, 

[Back to top](#table-of-contents)

### Trade-offs  

#### *Advantages*  
* The intermediate stages of MCTS can be used, without running it from the beginning.
* By playing in random layouts, it can identify the best moves by itself irrespective of the knowledge in that particular domain.

#### *Disadvantages*
* The optimal weights for the algorithm can be identified only after multiple iterations, this takes up most of the time.
* There is an issue with the storing of weights after several iterations.

[Back to top](#table-of-contents)

### Future improvements  
The defence agent starts to chase the opponent only after the food is being eaten. Instead, if it could predict the opponents move instead of patrolling only at the center, it could improve the efficiency.
[Back to top](#table-of-contents)
