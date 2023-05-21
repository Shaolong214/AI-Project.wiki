

## Conclusions and Learnings
**Learning**

From the report, it is clear that developing an AI agent for the Azul game requires an understanding of both the game's mechanics and the potential strategies and algorithms that could be applied. Different algorithms were evaluated, each with their own strengths and weaknesses:

Depth-First Search (DFS): DFS was an improvement over a random agent due to its ability to make decisions based on the state of the game, including avoiding placing tiles on the floor and ensuring that the number of picked-up tiles matched the available pattern line spaces. However, it lacks a system to prioritize goals, which limits its effectiveness.

A*: The A* algorithm was efficient but had a one-step-ahead limitation. It couldn't simulate and consider multiple future steps, which would have been beneficial for planning strategies and predicting the opponent's moves.

Weighted A* (WA*): WA* is an enhanced version of A* that includes a new cost calculation system to make better decisions. Despite its inability to think multiple steps ahead, the algorithm was superior to both DFS and A* in performance.

Q-learning: This method leveraged Q-function approximation to scale the learning process. While it made significant improvements over time, the agent's performance was dependent on a well-defined reward system, appropriate feature selection, and a balance between exploration and exploitation.

**Conclusion**

The report shows that the Weighted A* algorithm is currently the best among the tried techniques for creating an AI agent for the Azul game. This is mainly due to its ability to consider the adjacency score and the opponent's moves. However, it's important to note that its inability to think multiple steps ahead limits its effectiveness and results in lower rankings in the Tournaments. Future improvements could focus on this aspect to further enhance the performance of the AI agent.

Moreover, the report underscores the importance of safe coding practices and effective teamwork. By ensuring that original lists remain unchanged during variable duplication, maintaining readable code, and avoiding potential code conflicts among teammates, the team was able to streamline their workflow and focus on refining their agent.

Overall, while the development of an AI agent for Azul is challenging due to the game's complexity, the report provides valuable insights into different AI techniques, offering a starting point for future work in this area. With further iterations and improvements, these techniques could be further optimized to enhance performance.