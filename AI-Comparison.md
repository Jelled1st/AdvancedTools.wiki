# AI comparison test
## Description
AI or **A**rtificial **I**ntelligence is 'simulated' intelligence on a machine. For example playing a game of connect four and picking the best move each turn, path finding or even assistant robots 'who' learn to how to act to humans. For this project the AI will be made for the first purpose, playing board games, in this case Checkers or Draughts (English name). In this particular instance the AI will also not be learning. 

The intelligence of the AI, in this case, how good of a move it makes every turn, depends on a variety of factors, mostly on the algorithm it is using. Within these algorithm there are variables which change the outcome of the move. In this project the AI will be implemented using the Monte Carlo algorithm. (An explanation on this algorithm is below) Within this algorithm the variables are:
*  Sample size, the amount of random games the AI will play.
*  Search Depth, the amount of moves the AI will look ahead in the random games

**Evaluation Proposal:** Implement AI Agents MiniMax, Monte Carlo and a combination of the two (which will be referred to as Mini Carlo) and let them 'fight' each other on a simple board game and compare the total games won using different parameters for recursion depth (Minimax and Mini Carlo) and game samples (Monte Carlo and Mini Carlo).

**Relevance:** In most games the Monte Carlo algorithm can be applied as a descent to good opponent. Monte Carlo can also be used to find the probability of different outcomes or values in a process that is (heavily) dependent on random variables. Even though Monte Carlo can be applied in most games as an opponent, it does take some time to compute and therefore it becomes less viable in real-time games. Moreover, in most games certain enemies have a certain behavior, therefore Monte Carlo is probably most useful in turn-based games.

## Monte Carlo Algorithm
The idea behind Monte Carlo is that will sample an amount of simulations of a scenario and from these computations you can draw the information necessary. In (turn-based) games, the Monte Carlo algorithm is applied as follows. First you get all the possible moves or scenarios that can be made within 1 turn. For checkers this would be moving a piece or jumping over a piece. One by one each of these moves will be made and an amount of games will be played from that state forth. For each of those games there will be a winner (or draw), using this win value or score (if applied on a game were scores are more important than winning, soccer, though not turn-based, perhaps). With all these scores an average score can be calculated, and that for each possible move. using all these average scores we can than decide which average score is the best and therefore we may assume that the move which gave us that score is the best move possible.

## Sources
* Kenton, W. (2019, June 10). Monte Carlo Simulation Definition. Retrieved from Investopedia: https://www.investopedia.com/terms/m/montecarlosimulation.asp


