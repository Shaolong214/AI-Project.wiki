# Evolution of the approach

# Table of Contents
- [Overall situation on leader board](#Overall-situation-on-leader-board)
- [Weighted A* VS Random agent](#Weighted-A-VS-Random-agent)
  * [Demo](#demo)
  * [Zoom in](#zoom-in)
  * [Analysis](#Analysis)
- [Weighted A* VS Depth First Search (with goal)](#Weighted-A-VS-Depth-First-Search-with-goal)
  * [Demo](#demo)
  * [Zoom in](#zoom-in)
  * [Analysis](#Analysis)
- [Weighted A* VS Q Learning](#Weighted-A-VS-Q-Learning)
  * [Demo](#demo)
  * [Zoom in](#zoom-in)
  * [Analysis](#Analysis)
- [Q Learning VS Random Agent](#Q-Learning-VS-Random-Agent)
  * [Demo](#demo)
  * [Zoom in](#zoom-in)
  * [Analysis](#Analysis)
- [Q Learning VS Depth First Search (with goal)](#Q-Learning-VS-Depth-First-Search-with-goal)
  * [Demo](#demo)
  * [Zoom in](#zoom-in)
  * [Analysis](#Analysis)
- [Depth First Search (with goal) VS Random Agent](#Q-Learning-VS-Random-Agent)
  * [Demo](#demo)
  * [Zoom in](#zoom-in)
  * [Analysis](#Analysis)


## Overall situation on leader board

#### Best approach competition results: Position - xx/xx | Percentile - xx% 

--leave a space for image--

[Back to top](#table-of-contents)



## Weighted A* VS Random agent
----

Firstly, comparing weighted A* agent with a random agent.

### Demo

![](https://github.com/COMP90054-2023S1/assignment3-azul--team-_70/blob/a001836d6e7fd27042d7f30ea271b332f8b8995d/agents/t_070/images_wiki/A.gif)

[Back to top](#table-of-contents)

#### Competition results: 

| Agent 0: Random Agent| Agent 1: A*|
|-----------------|:-------------|
| 40 | 0|

[Back to top](#table-of-contents)

#### Zoom in  

[Back to top](#table-of-contents)

#### Analysis

| Pros | Cons |
|-----------------|:-------------|
| ... | ... |
| ... | ... |

[Back to top](#table-of-contents)

----
## Weighted A* VS Depth First Search (with goal)
----

### Demo

[Back to top](#table-of-contents)

#### Competition results: 

| Agent 0: A*| Agent 1: DFS|
|-----------------|:-------------|
| 80 | 0|

[Back to top](#table-of-contents)

#### Zoom in  

![](https://github.com/COMP90054-2023S1/assignment3-azul--team-_70/blob/a001836d6e7fd27042d7f30ea271b332f8b8995d/agents/t_070/images_wiki/A_B_1.png)

**Round 1**

*Similarities*

During round 1, in most of the cases, both agent 0 and 1 are trying to put the tiles on the pattern line instead of floor when there are still enough spaces on the pattern line. Moreover, both agents consider to pick up the number of tiles to exact match the number of spaces on a pattern line. There is not an obvious mark difference after round 1. Both agents are 0 marks.

*Differences*

However, A* did better than DFS. As the image below, A* also consider to prior to fill in the pattern line with smaller index. Thus, A* has the flow path of *1 B placed in pattern line 1* --> *2 Y placed in patten line 2* --> *3 K placed in pattern line 3* --> *3 K placed in pattern line 4*. While, for DFS, it did not consider which pattern line shall be filled in first. For example, the DFS has the actions *3 W placed in pattern line 3* just in its second turn. Under such case, its 1st and 2nd pattern lines are still empty. 

![](https://github.com/COMP90054-2023S1/assignment3-azul--team-_70/blob/a001836d6e7fd27042d7f30ea271b332f8b8995d/agents/t_070/images_wiki/A_B_2.png)

**Round 5**

In the final round, the advantage of considering the priority of pattern line is obviously appeared. This is because the pattern line with smaller index only requires smaller amount of tiles to be full filled. And therefore it would be earlier to move to the wall. And the more tile on the wall, the more marks an agent will get. Thus, A* agent now has a greater advantage than DFS agent. Another thing worth notice is that there is a relatively serious bad action did by DFS agent. It had *5 K placed in floor line* which deleted lots of marks. 

[Back to top](#table-of-contents)

#### Analysis

| Pros | Cons |
|-----------------|:-------------|
| ... | ... |
| ... | ... |

[Back to top](#table-of-contents)



----
## Weighted A* VS Q Learning
----

### Demo

![](https://github.com/COMP90054-2023S1/assignment3-azul--team-_70/blob/a001836d6e7fd27042d7f30ea271b332f8b8995d/agents/t_070/images_wiki/A_Q.gif)


[Back to top](#table-of-contents)

#### Competition results: 

| Agent 0: A*| Agent 1: DFS|
|-----------------|:-------------|
| 40 | 0|

[Back to top](#table-of-contents)

#### Zoom in  

![](https://github.com/COMP90054-2023S1/assignment3-azul--team-_70/blob/a001836d6e7fd27042d7f30ea271b332f8b8995d/agents/t_070/images_wiki/A_Q_1.png)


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
## Q Learning VS Random Agent
----

### Demo

![](https://github.com/COMP90054-2023S1/assignment3-azul--team-_70/blob/a001836d6e7fd27042d7f30ea271b332f8b8995d/agents/t_070/images_wiki/QLearning.gif)

[Back to top](#table-of-contents)

#### Competition results: 

[Back to top](#table-of-contents)

#### Zoom in  

[Back to top](#table-of-contents)

#### Analysis

| Pros | Cons |
|-----------------|:-------------|
| ... | ... |
| ... | ... |

[Back to top](#table-of-contents)




----
## Q Learning VS DFS
----
### Demo

[Back to top](#table-of-contents)

#### Competition results: 

[Back to top](#table-of-contents)

#### Zoom in  

[Back to top](#table-of-contents)

#### Analysis

| Pros | Cons |
|-----------------|:-------------|
| ... | ... |
| ... | ... |

[Back to top](#table-of-contents)


----
## DFS VS Random Agent 
----

### Demo

[Back to top](#table-of-contents)

#### Competition results: 

[Back to top](#table-of-contents)

#### Zoom in  

[Back to top](#table-of-contents)

#### Analysis

| Pros | Cons |
|-----------------|:-------------|
| ... | ... |
| ... | ... |

[Back to top](#table-of-contents)