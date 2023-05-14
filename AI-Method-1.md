# AI Method 1 - Enforced Hill Climbing Approach

# Table of Contents
- [Enforced Hill Climbing](#enforced-hill-climbing)
  * [Motivation](#motivation)
  * [Application](#application)
  * [Solved challenges](#solved-challenges)
  * [Trade-offs](#trade-offs)     
     - [Advantages](#advantages)
     - [Disadvantages](#disadvantages)
  * [Future improvements](#future-improvements)

## Enforced Hill Climbing

### Motivation  

The reasons to use the enforced hill climbing approach as the first searching method is as below. Enforced hill climbing is nested with a Breadth-first search approach. While, inspired by the provided Breadth-first search file [example.bfs](https://github.com/COMP90054-2023S1/A3_public_template/blob/3c89286e748ea39991a9cb27a64a1938cfe20eca/agents/t_XXX/example_bfs.py#L47), I have an overall idea about how Breadth-first search approach is working when facing the specific situation of Azul game. Moreover, once set up reasonable goals, the agent would avoid completely random actions which could improve the points. Thus, I decide to extend Breadth-first search by writing a enforced hill climbing approach and setting up reasonable goals.

[Back to top](#table-of-contents)

### Application  

**Define goals**

If the player's action is not ```ENDROUND``` and ```STARTROUND```

|code | Game Goals| Explanation |
|-----------|-----------------|:-------------|
| ```action[2].num_to_floor_line == 0```| No tile(s) put on the floor | Because tiles on the floor will delete mark(s)|
| ```action[2].number == action[2].num_to_pattern_line```| The number of picked up tiles = the number of pattern line space in a row  | Because tiles can move to the wall directly when a pattern line is full filled |
|```leftOver == action[2].number```| The new picked up tiles = the left over spaces in a pattern line | Because tiles can move to the wall when a pattern line is full filled |
|```not state.first_agent_taken``` | Not the 1st person pick up tils from centre | Because it would delete 1 mark|

**Define heuristic**

For the simplify purpose, the heuristic is just a null heuristic.

[Back to top](#table-of-contents)

### Solved Challenges

[Back to top](#table-of-contents)


### Trade-offs  

#### *Advantages*  
Enforced hill climbing approach is a straightforward approach which is easy to implement and understand. It is a good starting point to explore and be familiar with the game rule and code structures. To be more specific, comparing with Monte-Carlo tree search method, it does not need to create a separate Q-table to update the indicators after each iteration. While comparing with Markov Decision Processes, it does not need to calculate the transition probabilities and set up reward functions. Also, after setting the goals to the enforced hill climbing agent, it will avoid put down tiles completely random. For example, the agent will not put down tiles directly to floor when there are still pattern line(s) available. By achieve the goals, this agent would be good enough to win the [random Agent](https://github.com/COMP90054-2023S1/assignment3-azul--team-_70/blob/master/agents/generic/random.py). 

#### *Disadvantages*
As the payoff of being a straightforward approach, enforced hill climbing is not strong enough to be a player to attend the class competition.

[Back to top](#table-of-contents)

### Future improvements  

From the heuristic function aspect, to improve the performance, replace the null heuristic by a well-defined one. For example, the heuristic logic could be as follows. The middle row (i.e., the 3rd row) of the pattern line is worth more than other pattern lines (i.e., the 1st, 2nd, 4th, 5th rows). I.e., the player would prefer picking up tiles that are available to put on the third pattern lines. Because once the middle pattern line is full filled, it could move to the third row of the wall. While, the tiles in the middle row of the wall would be easier to link with tiles on other rows. Note that ```ROW_BONUS = 2``` and ```COL_BONUS = 7```. It means that the player could get extra 2 or 7 marks if the player is able to get a row or column full filled with tiles. And therefore get more points to win the game. 

From the AI-related technique aspect, to improve the performance, replace this enforced hill climbing approach with a more complex one. For example A* or Q learning. 

[Back to top](#table-of-contents)
