# AI Method 2 - Weighted A*(WA*)

Your notes about this part of the project, including acknowledgement, comments, strengths and limitations, etc.

You **do not** need to explain the algorithm. Please tell us how you used it and how you applied it in your team.

If you use greed best first search, then, you can explain about what is the problem (state space model, especially how you define the state, how your define the goal), and heuristic function (as specific as possible) that you used. 

If you use MCTS, then, you can explain about what tree policy/simulation policy you used, how many iteration did you run, what is your reward function, the depth of each simulation etc.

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


[Back to top](#table-of-contents)

### Application  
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