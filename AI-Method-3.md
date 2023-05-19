# AI Method 3 - Q Learning

Your notes about this part of the project, including acknowledgement, comments, strengths and limitations, etc.

You **do not** need to explain the algorithm. Please tell us how you used it and how you applied it in your team.

If you use greed best first search, then, you can explain about what is the problem (state space model, especially how you define the state, how your define the goal), and heuristic function (as specific as possible) that you used. 

If you use MCTS, then, you can explain about what tree policy/simulation policy you used, how many iteration did you run, what is your reward function, the depth of each simulation etc.

# Table of Contents
- [Q-function approximation](#Q-function approximation )
  * [Motivation](#motivation)
  * [Application](#application)
  * [Solved challenges](#solved-challenges)
  * [Trade-offs](#trade-offs)     
     - [Advantages](#advantages)
     - [Disadvantages](#disadvantages)
  * [Future improvements](#future-improvements)

## Q-function approximation

### Motivation  
Q-function approximation offers a robust solution to the challenge of mastering complex board games like Azul, which has a vast state-action space. The sheer number of potential game configurations makes it impractical to compute or store exact Q-values for every possible state-action pair. Hence, the need for function approximation.

Q-function approximation leverages the notion that certain strategic elements in Azul, represented as features, can predict the future reward of actions. By assigning weights to these features, the agent can estimate Q-values without needing to encounter every possible scenario, allowing for more efficient and scalable learning.

Furthermore, the use of a linear combination of features facilitates interpretability. The weights learned provide insights into the importance of each feature for achieving high game scores, making the model not just a black-box predictor, but also a tool for understanding effective strategies in Azul.

[Back to top](#table-of-contents)

### Application  
**Class Definition**

The myAgent class represents the reinforcement learning agent. It has several instance variables and methods for learning and decision-making:

```__init__```: Initialises the agent with its ID, game rules, and learning parameters. This function also sets up the agent's grid state, weight vector, and tile count.

`save_weights` & `load_weights`: These methods save the current weight vector to a JSON file and load it back, allowing the agent to retain its learning progress across multiple game sessions.

`get_legal_actions`: This function retrieves all legal actions for a given state.

`extract_features`: Given a game state and an action, this function extracts useful features that the agent uses to make decisions. It also updates the local grid state and tile count.

`get_q_value`: This function calculates the Q-value for a given state and action based on the agent's current weight vector.

`SelectAction`: This function uses an epsilon-greedy strategy to choose an action. It either explores by choosing a random action (with probability epsilon) or exploits by choosing the action that yields the highest Q-value (with probability 1 - epsilon). Epsilon decays over time, gradually shifting the agent's strategy from exploration to exploitation.

`update_weight_vector`: This function uses the temporal difference learning rule to update the weight vector based on the reward of the current action and the maximum Q-value of the next state.

`best_action`: This function selects the action with the highest Q-value. If there are multiple actions with the same highest Q-value, it chooses one at random.

`calculate_reward`: This function calculates the reward for an action based on the features extracted from the current game state and the action.

**Learning Parameters**

The agent uses several parameters to control its learning process:

`alpha` (learning rate): Determines the extent to which newly acquired information overrides old information. A high alpha allows the agent to learn quickly, but it may also cause it to forget useful past knowledge.

`discount` (discount factor): Controls the importance of future rewards. A high discount factor encourages the agent to prioritize long-term benefits over immediate rewards.

`epsilon` (exploration rate): Controls the balance between exploration and exploitation. It starts at 1.0 (100% exploration) and decays over time, encouraging the agent to explore more at the beginning and exploit its learned knowledge more as it gains experience.

`epsilon_min` & `epsilon_decay`: These parameters control the decay of epsilon. The agent continues to explore at a decreasing rate until epsilon reaches epsilon_min.

**Feature Extraction**

The `extract_features` function is critical for the agent's decision-making process. It extracts three key features from the game state and action:

`complete_pattern_lines_added`: The difference in the number of completed pattern lines between the current and next state.

`floor_score_change`: The change in floor tile scores between the current and next state.

`bonus_change`: The change in bonuses (row, column, and set bonuses) between the current and next state.

The agent uses these features to estimate the Q-value of a state-action pair and to# The text is cut-off, the assistant needs to finish the sentence before moving forward with the report

**Q-Value Calculation**

The `get_q_value` function calculates the Q-value for a state-action pair. It extracts the features from the state-action pair and multiplies each feature value by its corresponding weight from the weight vector. The Q-value is the sum of these products. This Q-value represents the expected future reward of taking a certain action in a certain state, based on the agent's current knowledge.

**Weight Vector Update**

The `update_weight_vector` function uses the temporal difference learning rule to update the weight vector. It first calculates the difference (delta) between the updated Q-value estimate and the old Q-value. The updated Q-value estimate is the sum of the current reward and the discounted maximum Q-value of the next state.

The function then updates the weight of each feature by adding the product of alpha, delta, and the feature value to the old weight. This update rule encourages the agent to increase the weight of features that lead to higher rewards and decrease the weight of features that lead to lower rewards.

**Action Selection**

The `SelectAction` function uses an epsilon-greedy strategy to choose an action. If the agent is not in training mode, it simply chooses the action with the highest Q-value. In training mode, the agent chooses a random action with probability epsilon (exploration) and the action with the highest Q-value with probability 1 - epsilon (exploitation).

As the agent gains experience, epsilon decays, causing the agent to gradually shift from exploration to exploitation. This strategy allows the agent to explore the action space sufficiently in the early stages of learning while exploiting its learned knowledge in the later stages.

**Reward Calculation**

The `calculate_reward` function calculates the reward for an action based on the features extracted from the game state and the action. It gives a positive reward for each completed pattern line added and each bonus change, and a negative reward for each floor score change. If none of these conditions are met, it assigns a default negative reward, encouraging the agent to avoid actions that do not change the game state beneficially.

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
Q-function approximation, as employed in the Azul game agent, brings a balance between computational efficiency and the ability to generalize from learned experiences. However, like all algorithms, it comes with a trade-off between benefits and limitations.
 
#### *Advantages*  
On the benefit side, Q-function approximation tackles the curse of dimensionality often associated with traditional Q-learning in large state spaces like Azul. It allows the agent to generalize from previous experiences to unseen states, which is not possible with traditional Q-learning that works on a state-action pair basis. Q-function approximation uses weights assigned to specific features of the state-action pairs to make predictions, effectively reducing the amount of memory needed and the computational power required. This makes it a scalable and efficient method for reinforcement learning in complex games.

Another advantage is its ability to continuously update and improve its policy over time. The epsilon-greedy action selection strategy ensures that the agent explores the action space thoroughly in the early stages of learning, while gradually shifting to exploit its learned knowledge as it gains more experience. This makes the agent adaptive and capable of improving its performance over time.

#### *Disadvantages*
On the downside, a notable limitation is the quality of the approximation highly depends on the chosen features. Feature selection is critical; poorly selected or insufficient features can lead to a bad approximation and thus poor agent performance. The features need to be carefully chosen to adequately capture the essential aspects of the game state that influence the future reward.

Moreover, Q-function approximation involves a balance between exploration and exploitation, controlled by the epsilon parameter. Setting this balance is tricky; too much exploration can lead to randomness in action selection, while too much exploitation can prevent the agent from discovering potentially better actions.

Lastly, the learning rate and discount factor parameters need to be set correctly. Improper values can lead to slow convergence or even divergence of the learning algorithm.

In conclusion, while Q-function approximation provides a powerful way to handle large state spaces like in Azul, it also requires careful feature selection and parameter tuning, and it faces challenges in balancing exploration and exploitation.

[Back to top](#table-of-contents)

### Future improvements  
Feature Engineering: The current set of features used for learning might not be sufficient or optimal. Incorporating more game-specific features might improve performance. For example, one could consider the state of the opponent's board, the tiles remaining in the factory, and the types of tiles that have been previously picked by the players.

Reward Function: The current reward function is quite simple and could potentially be improved. For example, it might be beneficial to add rewards or penalties for certain strategic decisions such as filling up a specific pattern line or keeping a low number of floor tiles.

Exploration vs Exploitation: The agent currently uses an epsilon-greedy strategy for balancing exploration and exploitation. While this is a good starting point, more sophisticated strategies, such as Upper Confidence Bound (UCB) or Thompson Sampling, could potentially yield better results.

Learning Rate and Discount Factor: The learning rate and discount factor are currently static. Implementing a schedule to adapt these parameters over time could improve the learning efficiency.

Model Saving and Loading: The current model saves and loads weights at each step, which may be inefficient. Implementing a more robust system for saving and loading the model, such as periodically saving or upon significant changes, might improve performance and stability.

[Back to top](#table-of-contents)