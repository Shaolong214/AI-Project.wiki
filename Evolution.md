# Evolution of the approach

# Table of Contents
- [A* VS Random agent](#A-VS-Random-agent)
  * [Demo](#demo)
  * [Zoom in](#zoom-in)
  * [Analysis](#Analysis)
- [A* VS Depth First Search (with goal)](#A-VS-Depth-First-Search)
  * [Demo](#demo)
  * [Zoom in](#zoom-in)
  * [Analysis](#Analysis)
- [A* VS Q Learning](#A-VS-Q-Learning)
  * [Demo](#demo)
  * [Zoom in](#zoom-in)
  * [Analysis](#Analysis)
- [Weighted A* VS A*](#Weighted-A-VS-A-start)
  * [Demo](#demo)
  * [Zoom in](#zoom-in)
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




[Back to top](#table-of-contents)

#### Competition results: 

| Agent 0: A*| Agent 1: Q Learning|
|-----------------|:-------------|
| 44 | 24|

[Back to top](#table-of-contents)

#### Zoom in  

![](https://github.com/COMP90054-2023S1/assignment3-azul--team-_70/blob/3134bb879d1f89459bbe31e67657248bb4cf1a12/agents/t_070/images_wiki/A_Q_1.png)


*Similarities*

Both Q learning and A* agent consider to full fill the left over spaces on pattern line, so that they can be move to wall and earn marks. However, A* also consider to prior to fill in the pattern line with smaller index as mentioned before.

*Worth Notice*

Although both Q learning avoid to put tiles directly on the floor in most of the case. In round 2, there is a terrible situation which Q Learning has to face. In such case, all the pattern lines are filled with tiles. And all the factories has run out of the tiles. Thus, Q learning agent has to pick up tiles from the centre. And very unluckily, the agent picked up 8 white tiles. And given all the tiles currently on pattern lines are not white, the agent can only put them on the floor. And therefore exist a *8 W placed in floor line* action. 


[Back to top](#table-of-contents)

#### Analysis

| Pros | Cons |
|-----------------|:-------------|
| ... | ... |
| ... | ... |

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

#### Zoom in  

[Back to top](#table-of-contents)

#### Analysis

| Pros | Cons |
|-----------------|:-------------|
| ... | ... |
| ... | ... |

[Back to top](#table-of-contents)




