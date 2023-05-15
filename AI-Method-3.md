# AI Method 3 - Q Learning

Your notes about this part of the project, including acknowledgement, comments, strengths and limitations, etc.

You **do not** need to explain the algorithm. Please tell us how you used it and how you applied it in your team.

If you use greed best first search, then, you can explain about what is the problem (state space model, especially how you define the state, how your define the goal), and heuristic function (as specific as possible) that you used. 

If you use MCTS, then, you can explain about what tree policy/simulation policy you used, how many iteration did you run, what is your reward function, the depth of each simulation etc.

# Table of Contents
- [Q Learning](#q-learning)
  * [Motivation](#motivation)
  * [Application](#application)
  * [Solved challenges](#solved-challenges)
  * [Trade-offs](#trade-offs)     
     - [Advantages](#advantages)
     - [Disadvantages](#disadvantages)
  * [Future improvements](#future-improvements)

## Q Learning

### Motivation  


[Back to top](#table-of-contents)

### Application  

[Back to top](#table-of-contents)

### Solved Challenges

**Challenge 1:  The game stops after 3 illegal actions**

The Azul game window can pop out. But due to illegal actions exist, the game will terminal eventually. There are two behaviours we adopted to fix this issue. Firstly, we use the initial 15s to train the Q learning agent. At that training stage, the model selected the proper action but forget to return that selected actions back to the game. So that the game does not know our proper actions and therefore led to illegal actions. Moreover, for the safety consideration, we copy the state variables (i.e., ```next_game_state```  and ```new_state```) under the process of *extract features* and *select actions* respectively. Now, the issue successfully fixed and we can finish the game from the beginning till the end.

**Challenge 2: Weights are not optimal**

The way to decide a suitable 

**Challenge 3: Save trained weights**

After the weights are trained. It should be saved.

[Back to top](#table-of-contents)


### Trade-offs  
#### *Advantages*  


#### *Disadvantages*

[Back to top](#table-of-contents)

### Future improvements  

[Back to top](#table-of-contents)