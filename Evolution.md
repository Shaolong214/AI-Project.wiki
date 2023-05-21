# Evolution of the approach

# Table of Contents
- [A* VS Random agent](#A-VS-Random-agent)
  * [Demo](#demo)
  * [Analysis](#Analysis)
- [A* VS Depth First Search (with goal)](#A-VS-Depth-First-Search)
  * [Demo](#demo)
  * [Analysis](#Analysis)
- [A* VS Q Learning](#A-VS-Q-Learning)
  * [Demo](#demo)
  * [Analysis](#Analysis)
- [Weighted A* VS A*](#Weighted-A-VS-A-start)
  * [Demo](#demo)
  * [Analysis](#Analysis)


## A* VS Random agent
----
Considering that A* was the first agent we completed that worked well, we use this agent as the baseline, and the logic for this A* is that the number of tiles taken at a action should ideally satisfy the condition that their number plus the number of tiles already on the pattern line equals the actual number of tiles required to be placed on that pattern line. That is, the first version of A* inapproach two.

Firstly, comparing A* agent with a random agent.

### Demo

![](https://github.com/COMP90054-2023S1/assignment3-azul--team-_70/blob/a001836d6e7fd27042d7f30ea271b332f8b8995d/agents/t_070/images_wiki/A.gif)

[Back to top](#table-of-contents)

#### Competition results: 

| Agent 0: Random Agent| Agent 1: A*|
|-----------------|:-------------|
| 0 | 40|

[Back to top](#table-of-contents)

#### Analysis

The result of this contest is obvious, as the actions of the random agent are completely random, so even though the values in this A* are set more simply, it can still easily outperform the random actions.

[Back to top](#table-of-contents)

----
## A* VS Depth First Search (with goal)
----

### Demo

![](https://github.com/COMP90054-2023S1/assignment3-azul--team-_70/blob/f72b0b0706daec5fab5d0576253c5931eefbc7ea/agents/t_070/images_wiki/A_B.gif)

[Back to top](#table-of-contents)

#### Competition results: 

| Agent 0: A*| Agent 1: DFS|
|-----------------|:-------------|
| 61 | 2|

[Back to top](#table-of-contents)

#### Analysis
It can be see that DFS has been greatly improved over the random agent, but since the agent can only select an action if its goal is met, else it can only return a random action when it doesn't find a action match for its goal,and when a random action is chosen, this inevitably leads to the tile falling onto the floor, resulting in a large deduction of points, a situation that is particularly noticeable at the end of each round. Which makes it less effective than A*, which uses priority to select actions, even though the two agents are set to a similar goal.

[Back to top](#table-of-contents)



----
## A* VS Q Learning
----

### Demo

![](https://github.com/COMP90054-2023S1/assignment3-azul--team-_70/blob/master/wiki-template/images/AstarQlearning.gif)


[Back to top](#table-of-contents)

#### Competition results: 

| Agent 0: A*| Agent 1: Q Learning|
|-----------------|:-------------|
| 44 | 24|

[Back to top](#table-of-contents)

#### Analysis
The QLearning agent is a significant improvement over the previous random and DFS in that it considers not only the number of tiles taken, as A* does, but also how to get as many bonuses (horizontal or vertical) on the right wall as possible, but it fails to beat this A* because we have still not fully succeeded in training its weight, resulting in a somewhat confusing behaviour.
On the other hand, this may be related to the fit of QLearning itself to this game, i.e. it is difficult for this off-policy algorithm to explore the environment and collect strategies to complete the optimization in this huge game space.

[Back to top](#table-of-contents)

----
## Weighted A* VS A*
----

### Demo

![](https://github.com/COMP90054-2023S1/assignment3-azul--team-_70/blob/Jingyuan_Liu_1402044/wiki-template/images/A%26WA_Demo.gif)

[Back to top](#table-of-contents)

#### Competition results: 
| Agent 0: WA*| Agent 1: A*|
|-----------------|:-------------|
| 55 | 29|
[Back to top](#table-of-contents)


#### Analysis
Finally, in the comparison of Weighted A* (the fourth version of A* in Approach Two) and A*, it is clear that WA* takes into account the adjacency score. As such, its changes on the wall distinctly expand from already laid tiles, thus achieving significantly higher adjacency scores in each round, and it scores more points than A* in the final total.

On the other hand, the consideration of an opponent's actions in WA* is only apparent towards the end of each phase, i.e., when one can no longer place appropriate tiles, it will prioritize choosing the tiles that the opponent wants and placing them in the floor. However, the probability of this situation occurring is relatively small, so this improvement is not very noticeable.

But overall, this WA* is still our best agent so far, but due to the limitations of A*'s own algorithm, it still cannot take into account multiple steps, so this agent is ranked around 60 in the Tournaments.

[Back to top](#table-of-contents)




