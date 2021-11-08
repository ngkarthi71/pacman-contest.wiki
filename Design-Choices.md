# Design Choices

Techniques used:
1. Heuristic Search
2. Monte Carlo Tree Search
3. Approximate Q-Learning

Agents:
1. Defensive agent
2. Offensive agent 

## General Comments

The algorithms work well in the unknown environment for the heuristic and MCTS.

## Comments per topic

## Offense
The offense agent operates to eat the food and go back home after eating the food. By using heuristics, if the Pacman wants to eat the food, or search for a power pallet, or want to go back home, in such cases, finding the shortest path can be very handy and save Pacman a lot of time

## Defense
The defense agent has two modes. One is to patrol mode and the other is the chasing mode. The Pac-man starts from its initial position and considers the boundaries and the layout. It starts moving towards the center of the layout and stays at the center until an enemy enters the home area. As it eats food, the defender will start chasing the opponent and kills it. Once again, there are no opponents in the home layout; hence the Pac-man will move towards the center and guard.