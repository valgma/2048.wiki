## Log
### 30.10. - 05.11.
Reading paper, searching explaninig links. Watched David Silver lectures on Reinforcement learning.
  * [Nature paper - pdf](https://www.gwern.net/docs/rl/2017-silver.pdf)
  * [AlgoGo Zero diagram](https://medium.com/applied-data-science/alphago-zero-explained-in-one-diagram-365f5abf67e0)
  * [Blog post about AG Zero](http://tim.hibal.org/blog/alpha-zero-how-and-why-it-works/)
  * [David Silver RL course](http://www0.cs.ucl.ac.uk/staff/d.silver/web/Teaching.html)

10h

### 06.11. - 12.11.
Implemented ugly version of 2048, using Numba. Naive MC search (just plays randomly from state, selects move with best avg score). Seems I cannot quite get the results that SO guy got, weird. It gets consistently to 2048 with 1000 plays per move though. Numba is very nice though, can do ca 20 000 game sims per second.

Ok, had a small bug in MC score calc. Now works better, getting 2048 with 100 sims, sometimes 4096 with 1000. Quite close to SO guy. Also added support for parallel comp - needs newest Numba though. About doubled the speed.

After fixing another bug, the results are same as SO guy. Somewhat slower though.
  * [StackOverflow post about naive MC search](https://stackoverflow.com/questions/22342854/what-is-the-optimal-algorithm-for-the-game-2048/23853848#23853848)
  * [Numba](http://numba.pydata.org/)

Ideas from Ardi/Tambet & discussion
  * Use binary feature vector instead of powers of 2.
  * Score should be a good indicator for value function.
  * Value function could be 1, if beat previous version, 0 if not.

Simple MC search. **Move count** vs **score**. Some small testing (20 samples) seemed to indicate that score does work a bit better than move_count, move_count didnt get over 2048 while score sometimes did.

Implemented MCTS using similar setup as AlphaGo Zero, except for NN ofcourse. In each leaf, game is simulated till end and then weighted score (divided by 105% of starting score) is propagated up. Hyperparamters (C_PUCT) might want tuning, currently gets to 4096 with 2000 sims per move consistently, slightly better than simple MC (empirically it seems that way atleast). About 10x slower than MC, Numba didn't like compiling dictionaries.

10h

### 04.12. - 10.12.
* Wrote some intro and background for the report checkpoint.  
  3h
* Wrote the 2048 in Golang and tried simulating. Single core was ~2x faster than single core numba. Parallel didn't work for some reason. Seems it makes sense to proceed with Python/C++.  
  3h
* Refactored the game & pipeline code. Now reasonable in class structure. Also, multiprocess approach - neural network runs in main process and each game in its own process. Interaction through queues - when game needs prediction, it puts it into NN evaluation queue, once that queue is long enouhg, the network evaluates and sends answers. After one game is over, the game process sends for each move (state, prediction, score) results to TrainingSet. Once enough games have been finished, the TrainingSet samples data and sends to NN for retraining.  
Currently no evaluation of NN training, simpy network is retrained each time.  
Big problem is that it is not trivial to make Tensorflow multiprocess, thus resulting only on concurrent NN. This combined with Python inefficiency, makes the pipeline very slow.  
  15h

### 11.12. - 17.12.
Meeting on Monday.
* Karl will investigate HPC options. Will try to port the code.
* Raul-Martin will investigate options to get NN running in separate processes/threads.
* Lembit will add option to run regular MCTS (without network) and train initially based on those results.
* Karl will investigate loss function.
* Value function still open.  
  2h

Some changes
* added possibility to train network initially with MC simulation (now game better results than MCST)
* changed sampling so that it should sample from 20 * N last games not only N
* changed training input for policy - now one hot vector to match categorical_crossentropy (this is still wrong..we want to match distribution)  
3h

Played around with network a bit, got it playing around 15k-30k score, only MC. Used data from around 1000 games to train it.  
3h