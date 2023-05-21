# AI Method 2 - Weighted A*(WA*)

# Table of Contents
- [Weighted A*](#WA*)
  * [Motivation](#motivation)
  * [Application](#application)
  * [Solved challenges](#solved-challenges)
  * [Trade-offs](#trade-offs)     
  * [Future improvements](#future-improvements)

## WA*

### Motivation  
This WA* agent was developed and implemented as an upgrade to BFS and DFS, and it addresses some of the shortcomings of these previous agents and does result in better performance.

[Back to top](#table-of-contents)

### Application  

The WA* evaluates the priority of each action primarily on the basis of the g and h values shown below：

**G-value**  
This g value is calculated based on the number of tiles taken and the adjacency score of the right wall.   
1.Therefore, the first part is use the number of tiles that will fall on the floor during a single take action, or the number of missing tiles that could not fill up the pattern line, as the cost. That is, the number of tiles taken at a time should ideally satisfy the condition that their number plus the number of tiles already on the pattern line equals the actual number of tiles required to be placed on that pattern line. When this g-value is zero, it means that the number of tiles taken perfectly fills a row of the pattern, and the smaller the value, the closer it is to this goal.

```python
        # Make the number of tiles taken match the pattern empty space that can be put as closely as possible 
        # Use this to calculate g, the actual consumption value
        if action[0] == utils.Action.TAKE_FROM_CENTRE or action[0] == utils.Action.TAKE_FROM_FACTORY:
            # if acton is ENDROUND Then return big value
            tile_grab = action[2]
            number_of_tiles = tile_grab.number
            pattern_line_dest = tile_grab.pattern_line_dest
            # Get the number of tiles already in the pattern line
            agent_state = state.agents[self.id]
            existing_tiles = agent_state.lines_number[pattern_line_dest]
            excess_tiles = number_of_tiles + existing_tiles - (pattern_line_dest + 1)
```

 
2.The second part is set the goal to ensure that in a single take action, the color of the selected tile and the pattern placement should ideally lead to maximizing adjacent tiles on the wall to score more points at the end of the round.
As shown in the figure below, where agent1 is the WA* agent, at the start of round 4 it can choose to place one black tile on the first row (creating two adjacencies score), or it can choose to place two blue tiles on the second row (also creating two adjacencies score), or it can place two yellow tiles on the second row (creating three adjacencies score). These three actions all result in a excess_tiles score of 0, but the third action has a lower adjacency_score, thus receiving a higher priority and therefore being chosen by the agent for execution.
![](https://github.com/COMP90054-2023S1/assignment3-azul--team-_70/blob/Jingyuan_Liu_1402044/wiki-template/images/hvalue.png)
![](https://github.com/COMP90054-2023S1/assignment3-azul--team-_70/blob/Jingyuan_Liu_1402044/wiki-template/images/hvalue1.png)

```python  
        # This value is whether the selected and placed tiles will receive a higher adjacency score in right wall   
            tile_grab = action[2]
            pattern_line_dest = tile_grab.pattern_line_dest
            # Get the current grid state
            agent_state = state.agents[self.id]
            grid_state = agent_state.grid_state
            # Get the column where the tile will be placed
            tile_type = tile_grab.tile_type
            grid_col = int(agent_state.grid_scheme[pattern_line_dest][tile_type])
            # Calculate adjacency score
            adjacency_score = 0
            # Check if there's a adjacent tile on the left
            if grid_col > 0 and grid_state[pattern_line_dest][grid_col - 1] == 1:
                adjacency_score += 1
            # Check if there's a adjacent tile on the right
            if grid_col < agent_state.GRID_SIZE - 1 and grid_state[pattern_line_dest][grid_col + 1] == 1:
                adjacency_score += 1
            # Check if there's a adjacent tile above
            if pattern_line_dest > 0 and grid_state[pattern_line_dest - 1][grid_col] == 1:
                adjacency_score += 1
            # Check if there's a adjacent tile below
            if pattern_line_dest < agent_state.GRID_SIZE - 1 and grid_state[pattern_line_dest + 1][grid_col] == 1:
                adjacency_score += 1
            adjacency_score = 4 - adjacency_score
```
It is worth noting that in the debugging I found that the number of tiles taken was still more important than the adjacency score, so I assigned a more important weight to it
```python 
            return g_value = (abs(5*excess_tiles)+(4 - adjacency_score))
```

**H-value** 

This h value is calculated based on the opponent number of tils taken and the adjacency score of the right wall. Since this selection of h value is similar to the features used in the calculation of g value, basically only the user_id is replaced
```python 
            opponent_id = 1 - self.id
```
On the other hand, since the agent should still consider its own behaviour first, the following weight assignments for g and h are assigned
```python 
calculate_g
            return 2*(excess_tiles + (4 - adjacency_score))
```
```python 
calculate_h
            return excess_tiles + (4 - adjacency_score)
```
So the whole process is to first calculate the f-value of the action (g+h = f) for one of the accepted rootstates, then put it in the priority list, then find its successor based on this rootstate and record its f-value in turn and put it in the list. Return the action when it finds f=0 (i.e. the target), or return it when the time is up or the list is empty an action with the smallest f.

[Back to top](#table-of-contents)

### Solved Challenges

Some of the difficulties encountered in the design and implementation process concerned firstly the design of the adjacency_score in the g-value. In algorithms like A*, it's difficult to simulate the actions after one step, so more distant goals cannot take effect. After further studying the rules and content of the Azul game, I designed the current goal. This goal conforms to the thought process of WA* and can also have a certain impact on the outcome.

On the other hand, there's the implementation of this idea, especially when it comes to calling functions within the Azul game to obtain the necessary information. This requires extensive reading of files like azul_model.

[Back to top](#table-of-contents)


### Trade-offs
The main escalation process in progressively refining this WA* is as follows：  
* A* (only consider the number of tiles taken, not sure what target should be set for the h value)  
* A* (set h-value to adjacency_score)  
* WA* (adjusts the weighting values for g and h)  
* WA* (set the previous g and h as a whole to the new g, i.e. consider own behaviour, set the new h to consider opponent's behaviour and set the weights accordingly)  
(This of course includes an upgrade of the code structure, including the data structures therein, etc.)  
  
In the process of designing the second version of A*, I thought about how h should be designed and also tested setting the colours to h value (to get bonuses for completing five colours), but this was not a good goal. After a lot of modifications, with a deeper understanding of the game, I came up with the current adjacency score and confirmed through testing that this h-value indeed helps improve the agent's performance. As shown in the figure below(After first round and after second round), agent0 is the current WA* (Weighted A*), while agent1 is the A* with only g-value. It can be seen that this h-value does indeed affect its action selection, resulting in WA* obtaining more points at the end of each sub-round, and it is also easier to quickly reach the game's end condition (completing the placement of any row on the wall).
![](https://github.com/COMP90054-2023S1/assignment3-azul--team-_70/blob/Jingyuan_Liu_1402044/wiki-template/images/compareh.png)
![](https://github.com/COMP90054-2023S1/assignment3-azul--team-_70/blob/Jingyuan_Liu_1402044/wiki-template/images/compareh1.png)
The other debugging was about the weights, including the number of tiles taken and the adjacency score, as well as the overall g and h. The current weights were arrived at after a lot of debugging, and the more desirable results were obtained.  
And finally the enhancement effect regarding the behavioural design of the opponent is actually minimal, because it is impossible to simulate and think about the second or third step in an algorithm like Astar, so it can only achieve the goal of interfering with the opponent in very few cases.



[Back to top](#table-of-contents)

### Future improvements  
This WA* with the current h-value setting does indeed outperform BFS and DFS in terms of performance, but it still falls short in some situations. For example, when the round is about to end with only centre-1 have tiles, it's basically very difficult to place the tiles perfectly on the pattern. Therefore, the strategy at this stage should be to consider the remaining types and quantities of tiles in the centre, and calculate the possible remaining pick-up times, so as to make the opponent pick up more remaining tiles for deduction points, or to avoid getting deducted points ourselves.

On the other hand, due to the inherent limitations of algorithms like A*, it is difficult to calculate the impact on the centre after picking up tiles from the factory. This may prevent it from finding the optimal long-term solution in certain situations, so it can only focus on the present，So using an algorithm such as MCT would improve on this aspect.

[Back to top](#table-of-contents)