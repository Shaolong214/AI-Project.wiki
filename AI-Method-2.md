# AI Method 2 - Weighted A*(WA*)

# Table of Contents
- [Weighted A*](#WA*)
  * [Motivation](#motivation)
  * [Application](#application)
  * [Solved challenges](#solved-challenges)
  * [Trade-offs](#trade-offs)     
     - [Advantages](#advantages)
     - [Disadvantages](#disadvantages)
  * [Future improvements](#future-improvements)

## WA*

### Motivation  
This WA* agent was developed and implemented as an upgrade to BFS and HC, and it addresses some of the shortcomings of these previous agents and does result in better performance.

[Back to top](#table-of-contents)

### Application  

The WA* evaluates the priority of each action primarily on the basis of the g and h values shown below：


The g-value is typically the actual cost from the start state to the current state. However, in the Azul game, taking tiles does not actually result in a tangible directly cost. Therefore, I use the number of tiles that will fall on the floor during a single take action, or the number of missing tiles that could not fill up the pattern line, as the cost. That is, the number of tiles taken at a time should ideally satisfy the condition that their number plus the number of tiles already on the pattern line equals the actual number of tiles required to be placed on that pattern line. When this g-value is zero, it means that the number of tiles taken perfectly fills a row of the pattern, and the smaller the value, the closer it is to this goal.

```python
def calculate_g(self, action, state):
        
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
            #print(excess_tiles)
            return abs(1.5*excess_tiles)
        return inf

```
The h-value is typically the estimat ecost from the current state to the goal state. I set the goal to ensure that in a single take action, the color of the selected tile and the pattern placement should ideally lead to maximizing adjacent tiles on the wall to score more points at the end of the round.
As shown in the figure below, where agent1 is the WA* agent, at the start of round 4 it can choose to place one black tile on the first row (creating two adjacencies score), or it can choose to place two blue tiles on the second row (also creating two adjacencies score), or it can place two yellow tiles on the second row (creating three adjacencies score). These three actions all result in a g-value of 0, but the third action has a lower h-value, thus receiving a higher priority and therefore being chosen by the agent for execution.
![](https://github.com/COMP90054-2023S1/assignment3-azul--team-_70/blob/Jingyuan_Liu_1402044/wiki-template/images/hvalue.png)
![](https://github.com/COMP90054-2023S1/assignment3-azul--team-_70/blob/Jingyuan_Liu_1402044/wiki-template/images/compareh1.png)


```python
    def calculate_h(self, action,state):
    
        # This h-heuristic is whether the selected and placed tiles will receive a higher adjacency score in subsequent walls
       
        if action[0] == utils.Action.TAKE_FROM_CENTRE or action[0] == utils.Action.TAKE_FROM_FACTORY:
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

            return 4 - adjacency_score

        return inf
```
g is 
h is 
g is more important


[Back to top](#table-of-contents)

### Solved Challenges

[Back to top](#table-of-contents)


### Trade-offs  
#### *Advantages*  


#### *Disadvantages*

[Back to top](#table-of-contents)

### Future improvements  

[Back to top](#table-of-contents)