# AI comparison test
## Description
AI or **A**rtificial **I**ntelligence is 'simulated' intelligence on a machine. For example playing a game of connect four and picking the best move each turn, path finding or even assistant robots 'who' learn to how to act to humans. For this project the AI will be made for the first purpose, playing board games, in this case Checkers or Draughts (English name). In this particular instance the AI will also not be learning. 

The intelligence of the AI, in this case, how good of a move it makes every turn, depends on a variety of factors, mostly on the algorithm it is using. Within these algorithm there are variables which change the outcome of the move. In this project the AI will be implemented using the Monte Carlo algorithm. (An explanation on this algorithm is below) Within this algorithm the variables are:
*  Sample size, the amount of random games the AI will play.
*  Search Depth, the amount of moves the AI will look ahead in the random games

**Evaluation Proposal:** Implement Monte Carlo algorithm on a checkers game and let it fight random agents and itself with different parameters for samples (game simulations played) and depth (moves made in the game simulations) compare the total games won out of an amount of games.

**Relevance:** In most games the Monte Carlo algorithm can be applied as a descent to good opponent. Monte Carlo can also be used to find the probability of different outcomes or values in a process that is (heavily) dependent on random variables. Even though Monte Carlo can be applied in most games as an opponent, it does take some time to compute and therefore it becomes less viable in real-time games. Moreover, in most games certain enemies have a certain behavior, therefore Monte Carlo is probably most useful in turn-based games.

## Justification
I chose to do something with AI's, because I am a fan of games like chess and I was wondering how AI's where implemented on such games. Secondly I chose to compare the Monte Carlo algorithm with different parameters, since I felt like it might be the most important. Of course the MiniMax algorithm would make the best possible move, but it can be terribly slow, especially on games like chess and checkers. Since MiniMax does get you the best move, but is in fact slow, it is sometimes combined with Monte Carlo, to have the best of both world and therefore I think that having a good understanding of Monte Carlo might be more important. Because of this, I also thought it would then be fun to see how the algorithm reacts to changes in parameters. Another reason why Monte Carlo _can_ be 'better' than MiniMax is that the Monte Carlo algorithm can be implemented on more than just games. It can for example also be used in finances.

## Monte Carlo Algorithm
The idea behind Monte Carlo is to sample an amount of simulations of a scenario and from these simulations you can get the most likely outcome. In (turn-based) games, the Monte Carlo algorithm is applied as follows. First you get all the possible moves or scenarios that can be made within 1 turn. For checkers this would be moving a piece or jumping over a piece. One by one each of these moves will be made and an amount of games will be played from that state forth. For each of those games there will be a winner (or draw), using this win value or score (if applied on a game were scores are more important than winning, soccer, though not turn-based, perhaps). With all these scores an average score can be calculated, and that for each possible move. using all these average scores we can than decide which average score is the best and therefore we may assume that the move which gave us that score is the best move possible.

## A small disclaimer
The greedy agent will make random moves, however it will always make a jump when possible. If multiple jumps are possible, it will pick a random one. This 'random' agent is implement in the checkers game as 'Greedy'. The first move the Monte Carlo agent makes each turn, the move it makes which is then to be evaluated, will be both jumps and regular moves, unless the board rules state that jumps are obligated, in which case it will only evaluate the jumps and make a jump. However, all other moves made in the samples by the Monte Carlo Agent will use the same random as the greedy agent, and will therefore make a jump whenever a jump is available.

## Comparing `Monte Carlo agent` vs. `Greedy agent`
The first comparison is between the Monte Agent, which uses the Monte Carlo algorithm, and the Greedy Agent. I compared the agents by slowly increasing the Monte Carlo samples, starting with 1, up to 100. On every comparison, I made the agents play 200 games against each other. 100 games where the Monte Carlo agent was white, and therefore had the opening move and 100 games where the greedy agent was white. 
![Monte Carlo Agent vs. Greedy Agent Results](https://github.com/Jelled1st/AdvancedTools/blob/master/wiki_images/monte_carlo_vs_greedy_graph.png)

### Analysis
In the graph can be seen that Monte Carlo with 1 sample will still win more than half the games from the greedy agent. This is because, even though that 1 sample still has a complete random outcome, Monte Carlo will still use the information whether it lost/won that 1 sample. The graph also shows that the difference between 1, 2, 3 and 4 samples is small. The amount of wins even go down on 2 and 4 samples compared to 1 and 3 samples, this indicates that so few samples is basically a random outcome, but still keep in mind that Monte Carlo still uses the small amount of information it has and therefore still has a better chance of winning than the greedy agent. In the graph can also be seen that from 40 samples forth it is almost a straight line, indicating that having more than 40 samples will not increase the amount of wins by a lot. Furthermore at 75 and 80 samples the win rate is maximized and from there it goes down. From this information we can assume that simply increasing the samples will not always guarantee a better win rate. From the graph can be said that the Monte Carlo agent at 80 samples will make for a good opponent.

## Comparing `Monte Carlo agent with variable samples` vs. `Monte Carlo agent with 80 samples`
The setup will be quite similar to the Monte Carlo vs greedy setup. There will be two Monte Carlo agents. One will play with 80 samples and the other one will be adjusted to compare. The reason to use 80 samples is because in the Monte Carlo vs greedy, 80 samples seemed to wield the best results. Similarly to the Monte Carlo vs greedy comparison, 200 games will be played for each comparison, 100 games where Monte Carlo with variable samples will play as white and 100 games where Monte Carlo with 80 samples will play white. 
![Monte Carlo Agent Variable samples vs. Monte Carlo 80 samples up to 200 samples](https://github.com/Jelled1st/AdvancedTools/blob/master/wiki_images/monte_carlo_var_vs_monte_carlo_80_200_graph.png) 
![Monte Carlo Agent Variable samples vs. Monte Carlo 80 samples up to 2000 samples](https://github.com/Jelled1st/AdvancedTools/blob/master/wiki_images/monte_carlo_var_vs_monte_carlo_80_2000_graph.png)
The first graph shows all the results up to 200 samples. The second graph goes up to 2000 samples.

### Analysis
The graph is kind of what you would expect. The Monte Carlo agent with variable samples start winning from Monte Carlo with 80 samples at around 80 samples. In the second graph, which shows results of up to Monte Carlo with 2000 samples vs. Monte Carlo with 80 samples, you can see that even if a Monte Carlo agent with 500 or more samples would not win all 100 games from Monte Carlo with 80 samples. Because of this and because of the fact that the wins can never be more than 100 (because that is the amount of games played) the graph takes a shape of a logarithmic function.

## Sources
* Kenton, W. (2019, June 10). Monte Carlo Simulation Definition. Retrieved from Investopedia: https://www.investopedia.com/terms/m/montecarlosimulation.asp
* Kroese, D. P., Brereton, T., Taimre, T., & Botev, Z. I. (2014). Why the Monte Carlo Method is so important today. (https://people.smp.uq.edu.au/DirkKroese/ps/whyMCM_final.pdf & https://onlinelibrary.wiley.com/doi/abs/10.1002/wics.1314)




