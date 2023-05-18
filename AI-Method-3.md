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

**Challenge 2: Features' weights are all zeros**

There were an issue exist when assigning the reward to each feature and then use those rewards as indictors to converge the features' weights. Initially we did not consider the situation where no reward could be given. This lead to an issue where all generated weights become 0s and never update the weights after each game session. Now we set those non-rewarded situations with a reward of -1. By doing so, we could generated weights with meaningful values for each game session.

**Challenge 3: Save trained weights**

After the weights are trained. It should be saved. Therefore, the agent could based on these saved weights from previous game to start the new game. I.e., the agent shall apply the experience learnt from past game to the new game. Initially we did not save those features' weights and each game is a new exploring journey for the agent. This led to a poor performance for the agent. By creating a ```save_weights()``` and ```load_weights()``` functions to save the old weights and load the old weights to the new game, the agent has a better intuition when making an action decision.

**Challenge 4: Tiles on floor**

**Challenge 5: Weights are not optimal**

Decide a suitable weight for each feature is essential. Thus, our model has a train model where by iterating over each game, the weight will update accordingly. And finally it will give better feature weights use in the competition. 

[Back to top](#table-of-contents)


### Trade-offs  
#### *Advantages*  


#### *Disadvantages*

[Back to top](#table-of-contents)

### Future improvements  
...
Since the state space for action is too large in this azul game, this may not be a good fit for an off-policy algorithm like q learning.

[Back to top](#table-of-contents)