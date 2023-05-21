# AI Method 1 - Depth-first search (Blind Search Approach)

# Table of Contents
- [Depth-first search](#Depth-first-search)
  * [Motivation](#motivation)
  * [Application](#application)
  * [Solved challenges](#solved-challenges)
  * [Trade-offs](#trade-offs)     
     - [Advantages & disadvantage](#advantages-disadvantage)
  * [Future improvements](#future-improvements)

## Depth-first search

### Motivation  

The reasons to use the depth-first search approach as the first searching method is as below. While, inspired by the provided breadth-first search file [example.bfs](https://github.com/COMP90054-2023S1/A3_public_template/blob/3c89286e748ea39991a9cb27a64a1938cfe20eca/agents/t_XXX/example_bfs.py#L47), I have an overall idea about how an agent is working when facing the specific situation of Azul game. Moreover, once set up reasonable goals to a blind search algorithm, the agent will avoid completely random actions. For example, an agent picks up four tiles and puts on the floor directly even when there are enough spaces on the pattern line as what an random agent may do. Thus, I decide to write a depth-first search approach using stack and setting up reasonable goals.

[Back to top](#table-of-contents)

### Application 

**Creating a stack**

A DFS is using a stack to achieve the last in first out (LIFO) feature. This is because DFS will explore node as deep as it can before move back and expand another node. I used a dummy situation as below to simulate how DFS is work in Azul game.

|Expansion node| Action | Factory | Pattern Lines | Wall |
|--------------|--------|---------|---------------|:-------------|
|0| pick up 1 white tile from factory 1 and put on pattern line 1| full filled factory| empty pattern lines | empty wall |
|1| pick up 3 red tile from factory 4 and put on pattern line 4| factory 1 disappeared 1 white tile| empty pattern lines| 1st row of wall filled with 1 white tile|
|2| pick up 2 blue tile from factory 3 and put on pattern line 2| factory 1 disappeared 1 white tile; factory 4 disappeared 3 red tiles| 4th pattern line filled with 3 red tiles| 1st row of wall filled with 1 white tile|
|...|...|...|...|...|

**Define goals**

If the agent's action is not ```ENDROUND``` and ```STARTROUND```, the DFS will check if the state is reaching a goal or not. And the agent will therefore choose the action which reach the goal. The goals are pre-defined based on the Azul game.

|code | Game Goals| Explanation |
|-----------|-----------------|:-------------|
| ```action[2].num_to_floor_line == 0```| No tile(s) put on the floor | Because tiles on the floor will delete mark(s)|
| ```action[2].number == action[2].num_to_pattern_line```| The number of picked up tiles = the number of pattern line space in a row  | Because tiles can move to the wall directly when a pattern line is full filled |
|```leftOver == action[2].number```| The new picked up tiles = the left over spaces in a pattern line | Because tiles can move to the wall when a pattern line is full filled |

```python
    def checkGoal(self, state, action):
        if action != "ENDROUND" and action != "STARTROUND":
            tile_grab = action[2]
            number_of_tiles = tile_grab.number
            color_of_tiles = tile_grab.tile_type
            put_pattern_num = tile_grab.num_to_pattern_line
            patternLine_index = tile_grab.pattern_line_dest + 1
            factory_index = action[1] + 1
            put_foor_num = tile_grab.num_to_floor_line
            # if no tile put on floor
            if put_foor_num == 0 : 
                return True
            # if the number of picked up tiles is exact the same as the number of pattern line space in one row
            if number_of_tiles == put_pattern_num: 
                return True
            # if the new picked up tiles can exact full fill the left over spaces in any pattern line
            if put_foor_num == 0  and number_of_tiles != put_pattern_num:
                for i in range(1,6):
                    if self.agent_state.lines_tile[i] == color_of_tiles:
                        currentFilled = self.agent_state.lines_number[i]
                        leftOver = patternLine_index - currentFilled
                        if leftOver   == number_of_tiles:
                            return True
            else:
                return False
```

The goals are successfully preformed when DFS agent play against [random Agent](https://github.com/COMP90054-2023S1/assignment3-azul--team-_70/blob/master/agents/generic/random.py).  

*Situation 1:* achieving the goal, pick up number of tiles to full fill the left over pattern line spaces

Before: there is only one yellow tile on pattern line 3.
![](https://github.com/COMP90054-2023S1/assignment3-azul--team-_70/blob/a001836d6e7fd27042d7f30ea271b332f8b8995d/agents/t_070/images_wiki/dfs1.png)

After perform the action *put 2 yellow tiles*, there are 3 pattern yellow tiles on pattern line 3.
![](https://github.com/COMP90054-2023S1/assignment3-azul--team-_70/blob/a001836d6e7fd27042d7f30ea271b332f8b8995d/agents/t_070/images_wiki/dfs2.png)

*Situation 2:* achieving the goal, pick up number of tiles to exact full fill the pattern line spaces
There are 4 red tiles on pattern line 4.
![](https://github.com/COMP90054-2023S1/assignment3-azul--team-_70/blob/a001836d6e7fd27042d7f30ea271b332f8b8995d/agents/t_070/images_wiki/dfs3.png)

**No heuristic**

Because DFS is a blind searching algorithm, thus I did not have any preference among features. In other words, there is not a clear indicator for an agent to consider. For example, the feature "do not put any tiles on floor" is more important than (or not as important as) "pick up the number of tiles exact match the pattern line index".


[Back to top](#table-of-contents)

### Solved Challenges

**How to define the goals**

To pre-define reasonable goals require a complete understanding about Azul game rules. However, as a person who never played such desk game before, I have no sense what it is going on at the very beginning. Thus, I start watching the [Azul game rule](https://www.ultraboardgames.com/azul/game-rules.php). After that I noticed that I need to make sure my agent delete as less marks as it can. And to achieve this expectation, I need to make sure the agent does not put tile on the floor at all. This indicates that the agent need to pick up the number of tiles which can exact full fill the pattern line. Thus, I set the rule as describe above.

[Back to top](#table-of-contents)

### Trade-offs  

#### *Advantages* and *Disadvantages* 

Depth-first search approach is a straightforward approach which is easy to implement and understand. It is a good starting point to explore and be familiar with the game rule and code structures. After setting the goals to the depth-first search agent, it will avoid put down tiles completely random. For example, in most of the cases, the agent will not *put down 4 tiles directly to floor when there are still pattern line(s) available*. By achieving the goals, this agent would be good enough to win the [random Agent](https://github.com/COMP90054-2023S1/assignment3-azul--team-_70/blob/master/agents/generic/random.py). However as the payoff of being a straightforward approach, depth-first search is not strong enough to be a player to attend the class competition.

To be more specific, comparing with Monte-Carlo tree search method, it does not need to create a separate Q-table to update the indicators after each iteration. In other words, DFS will not save the value for *pick up 1 white tile from factory 1 and put on pattern line 1*. And it is therefore cannot clarify if *pick up 1 white tile from factory 1 and put on pattern line 1* is better than *pick up 1 white tile from factory 1 and put on pattern line 3*. 

Comparing with heuristic method, it does not need to create the heuristic or cost values for each action and state. In other words, DFS will not have any preference if the action "do not put tiles on the floor" is more important than the action "pick up the number of tiles which can exact match the pattern line index".


[Back to top](#table-of-contents)

### Future improvements  

To improve the performance, it can upgrade to a heuristic approach. For example, I can write a heuristic approach with a logic as follow. The middle row (i.e., the 3rd row) of the pattern line is worth more than other pattern lines (i.e., the 1st, 2nd, 4th, 5th rows). I.e., the player would prefer picking up tiles that are available to put on the third pattern lines. Because once the middle pattern line is full filled, it could move to the third row of the wall. While, the tiles in the middle row of the wall would be easier to link with tiles on other rows. Note that ```ROW_BONUS = 2``` and ```COL_BONUS = 7```. It means that the player could get extra 2 or 7 marks if the player is able to get a row or column full filled with tiles. And therefore get more points to win the game. 

[Back to top](#table-of-contents)
