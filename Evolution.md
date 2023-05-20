# Evolution of the approach

# Table of Contents
- [Overall situation on leader board](#Overall-situation-on-leader-board)
- [Weighted A* VS Random agent](#Weighted-A-VS-Random-agent)
  * [Demo](#demo)
  * [Zoom in](#zoom-in)
  * [Analysis](#Analysis)
- [Weighted A* VS Breadth First Search (without goal)](#Weighted-A-VS-Breadth-First-Search-without-goal)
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
## Weighted A* VS Breadth First Search (without goal)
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

**Round 1**

*Similarities*

During round 1, in most of the cases, both agent 0 and 1 are trying to put the tiles on the pattern line instead of floor when there are still enough spaces on the pattern line. Moreover, both agents consider to pick up the number of tiles to exact match the number of spaces on a pattern line. There is not an obvious mark difference after round 1. Both agents are 0 marks.

*Differences*

However, A* did better than DFS. As the image below, A* also consider to prior to fill in the pattern line with smaller index. Thus, A* has the flow path of *1 B placed in pattern line 1* --> *2 Y placed in patten line 2* --> *3 K placed in pattern line 3* --> *3 K placed in pattern line 4*. While, for DFS, it did not consider which pattern line shall be filled in first. For example, the DFS has the actions *3 W placed in pattern line 3* just in its second turn. Under such case, its 1st and 2nd pattern lines are still empty. 

**Round 5**

In the final round, the advantage of considering the priority of pattern line is obviously appeared. This is because the pattern line with smaller index only requires smaller amount of tiles to be full filled. And therefore it would be earlier to move to the wall. And the more tile on the wall, the more marks an agent will get. Thus, A* agent now has a greater advantage than DFS agent. Another thing worth notice is that there is a relatively serious bad action did by DFS agent. It had *5 K placed in floor line* which deleted lots of marks. 

[Back to top](#table-of-contents)

#### Analysis


[Back to top](#table-of-contents)



----
## Weighted A* VS Q Learning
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
## Q Learning VS Random Agent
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