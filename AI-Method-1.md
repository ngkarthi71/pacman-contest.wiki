# AI Method 1 - Heuristic Approach using A* Algorithm

A* star algorithm is used for finding the shortest and fastest path to travel between any two positions in the maze.

# Table of Contents
- [Heuristic Approach](#Heuristic-Approach)
  * [Motivation](#motivation)
  * [Application](#application)
  * [Trade-offs](#trade-offs)     
     - [Advantages](#advantages)
     - [Disadvantages](#disadvantages)
  * [Future improvements](#future-improvements)

## Heuristic Approach

By using heuristics, if the Pacman wants to eat the food, or search for a power pallet, or want to go back home, in such cases, finding the shortest path can be very handy and save Pacman a lot of time. Apart from A* Algorithm, the following `strategies` are used for helping Pacman in avoiding enemies:

1. If the enemy comes near, the neighboring positions of the enemy are treated as wall. Heuristic completely avoids the walls and try to find a different route.

2. If the enemy comes nearby, based on maze height, we can move Pacman above or below immediately to go in the opposite direction too.

3. Normally, Pacman tries to go for the closest food, but if more food is present nearby that food item, then it recomputes the path and tries to grab on other closest food. Otherwise, it will return to home. This makes Pacman less greedy and the less time it stays in enemy territory, the safer it is. Also going back homes boosts to score.

4. If Pacman is in enemy territory, and an enemy comes nearby, if the pallet is nearby, Pacman tries to go in that direction (if the enemy is not in that direction), otherwise, it goes home.

5. A* is always used for recomputing the path whenever unexpected things happen.

### Motivation  

Even in the new unknown environment, A* can work perfectly and can help the attack agent. This gives the advantage of getting more points. Also, we can always know how and why our algorithm is making a decision which gives us the advantage of correcting it.  


[Back to top](#table-of-contents)

### Application  

A* is a heuristic algorithm. Mostly such pathfinding algorithms are used in maps or games to find the shortest paths and get an optimal solution.

[Back to top](#table-of-contents)


### Trade-offs  

#### *Advantages*  

1. Finding the shortest path fastly. 
2. Can go around an obstacle, instead of starting from the beginning, which makes it faster in a gaming environment.
3. It is a complete and optimal algorithm.

#### *Disadvantages*

1. Heuristic always requires to calculate the path and follow it. Whereas by using Machine learning, we can train the algorithm to become better by playing more games and learning from each of them. It gives them the advantage of handling `unknown situations`. Such algorithms are more reliable than Heuristic.

2. Strategies cannot always give the best result. The algorithm can make silly mistakes which can lead to losing the match.

[Back to top](#table-of-contents)

### Future improvements  

We wanted to merge the Heuristic which QLearnign to get the best out of both of them.

[Back to top](#table-of-contents)
