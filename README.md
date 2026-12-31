This repository contains:
A python code for ETH signal model creation, SWIGLU model. A new alternative model is available using Transformer neural network, still needs to be tested.
A Python code for backtest
A base for an execution system that can simulate trading alive using websocket.
Just added the execution system that was tested for 4927 minutes, working just fine and generating a return over 7.5% in the period with 22 trades.
Data base for minute data on ETH for the system to run and backtest
An optimized deep learning model.
A scale model to transform data without future contamination.
I included a paper explaining all the reasoning of the model creation, named paying attention in the right features is all that you need.
Important to mention that this is still a working in progress. 
I also included a new paper with a discussion on the target function creation. how it is important to use zscore in the target function, how the zscore increases Validation metrics, even though the new metrics cannot be compared to traditional metrics. There is another paper discussing the use of a target function that tries to detect if a recently established trend is sustainable and poised to prevail, instead of trying to find a new trend starting point, this seems to me to be a less risky and more profitable choice.
All the comments and documentations are far from ideal, and there are still many features to be tested and new ideas to be analysed. 
