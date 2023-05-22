# Analysis of the problem

The overall goal of this project is to create an agent to win the Azul game as many times as it can. Thus, firstly, as stated in section 1, a clear understanding about the coding structures and Azul game rules is essential. After that, it is time to generate an overall idea about how to define the agent's searching behaviour to make the agent win the game, as stated in section 2. Finally general comments in section 3.

## 1. Problem Analysis

### 1.1 Initial Goals 
To win the game, a player need to get a higher score when the game is over. Game over indicates that the players run out of the tiles or one player full filled one row (or one column) on the wall. To realise that, the following goals are worth considering during each round. Notice that these goals are just the initial ideas. The real implementations of the up-to-date goals are listed in each approach section. 

| Game Goals| Explanation |
|-----------------|:-------------|
| No tile(s) put on the floor | Because tiles on the floor will delete mark(s)|
| The number of picked up tiles = the number of pattern line space in a row  | Because tiles can move to the wall directly when a pattern line is full filled |
| The new picked up tiles = the left over spaces in a pattern line | Because tiles can move to the wall when a pattern line is full filled |
| Put more tiles on the middle row | Because it would be earlier to link other tiles on the wall |

### 1.2 Code structures
Below are a briefly explanation about how the code is working for player's action, pattern lines, floors and grid in the game.

#### 1.2.1 Player actions 

Players' action contains three components 1) action_type 2) factory_id 3) tile_grab

| Player action' s components| Explanation |
|-----------------|:-------------|
| ```action[0]``` | Action Type (take tiles from a factory or the centre area)|
| ```action[1]```  | Factory ID number |
| ```action[2]```  | Tiles information |

For the 1st component of the action, players can take tiles from either a factory or the centre area
| Action Type | Explanation |
|-----------------|:-------------|
| ```utils.Action.TAKE_FROM_FACTORY``` | Take tiles from a factory  |
| ```utils.Action.TAKE_FROM_CENTRE```  | Take tiles from the centre area |

Players can take tiles from factory number 1 to 5. Or the centre area numbered -1.
| ID number | Explanation |
|-----------------|:-------------|
| 0,1,2,3,4 | Take tiles from a factory  |
| -1  | Take tiles from the centre area |

Tile Grab includes the details about the tiles.
| Tile Grab | Explanation |
|-----------------|:-------------|
| ```tg.number``` | How many tiles is taken from a factory or the centre area |
| ```tg.tile_type``` | The colour of the tiles ( BLUE = 0, YELLOW = 1, RED = 2, BLACK = 3, WHITE = 4) |
| ```tg.num_to_floor_line``` |How many picked up tiles put on the pattern line |
| ```tile_grab.pattern_line_dest```| On which pattern line does those tiles putted on |
| ```tile_grab.num_to_floor_line```| How many left over tiles put on the floor if pattern line does not have enough spaces|

#### 1.2.2 Pattern Lines

| Code | Explanation |
|-----------------|:-------------|
| ```agent_state.lines_tile[i]``` | The tiles' colour in the pattern line. ( Empty = -1, BLUE = 0, YELLOW = 1, RED = 2, BLACK = 3, WHITE = 4)|
| ```agent_state.lines_number[i]```  |How many tiles already exist in the ith pattern line (i = 0,1,2,3,4) |

#### 1.2.3 Floor
| Code | Explanation |
|-----------------|:-------------|
| ```agent_state.floor```| 1 = tile exist; 0 = empty |
| ```agent_state.floor_tiles``` | The tiles' colour on the floor. ( BLUE = 0, YELLOW = 1, RED = 2, BLACK = 3, WHITE = 4) |

#### 1.2.4 Grids
| Code | Explanation |
|-----------------|:-------------|
| ```grid.scheme```| The tile's colour required at each position on the wall |
| ```grid.state``` | If a tile exist at this position on the wall|

## 2. Techniques trade-off

The techniques utilized are:

### 2.1 Blind searching

Depth-first search (DFS) approach is straightforward and easy to implement. It could be a good starting point to be familiar with the game rules and code structures when facing the specific situation of Azul game. However, there are payoffs of the simplicity. Generally speaking, this approach can perform better than a random agent. This is because, instead of completely random choosing the next action, DFS agent will take pre-defined goals into consideration. But, as it does not have any preference among the goals, it will not perform better than for example a heuristic searching agent. 

### 2.2 Weighted A*
A* is a relative advanced approach. It contains reasonable heuristic and cost functions. Comparing with blind searching, A* will force agent to make more reasonable decisions by comparing the heuristic value for each action. And therefore earn more points. However, it can only consider one step further about the agent's behaviour. It means that it does not have a continuous thinking about what will happen from now on to for example five steps further. 

### 2.3 Q learning
Q learning approach is also a relative advanced approach. It trains different weights to different goals (features). By keep iteratively update the weight value for each feature from each chosen action. The agent's performance will improve accordingly. The approach only need to consider a subset of the states which make less complexity for programming.

### 2.4. Other approach tried

We also tried Monte Carlo tree search (MCTS) and Markov decision process (MDP). However, we did not fully create those kind of agents. For MDP, we stuck at creating transition set P(s'|s). This is because not like the maze moving behaviour (up/down/left/right). There are way many states. For example, one of the transition could be ```P(s' = line 1 exist 1 tile | s = 1st line empty, a = pick up 1 tile)``` or ```P(s' = line 2 exist 2 tiles| s = 2nd line exist 1 tile, a = pick up 1 same coloured tile)```. Apart from the fact that the agent could pick up any number of tiles from centre or the factory. The agent can also put any number of tiles to any pattern line or floor. Moreover, the pattern line index could chosen from one to five, similar for the wall index and the tiles colour. For the MCTS, we have an overall idea, but stuck at linking the selection, expansion, simulation and backpropagation to work together in the real coding performance. 

## 3. General Comments

(1). While coding the agents for Azul game, for the safety consideration, we use function ```copy.deepcopy()``` to duplicates variables. Thus, we will keep the original list unchanged while modify that duplicate list whatever we need. 

(2). During the programming procedure, we will write codes in a easy-to-read manner. To be more specific, we will avoid creating a big chunk contains lots of details within one function. Instead, we will separate the big chunk into several small functions. By doing so, it would be easier for us to debug and keep track the process.  

(3). Because there are three teammates in the group, avoid any potential code conflict is essential. Thus, we decide to start coding on our own branch. Then we will set up a pull request and assign a reviewer. Finally, we merge to the main branch based on the peer review result.  