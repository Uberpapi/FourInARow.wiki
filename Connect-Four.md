# Welcome to the FourInARow/ConnectFour wiki!

## Summary
This project concists of three parts, a rule based system in prolog that plays connect four, a SciKit-learn module for training a neural network and a TCP socket communication to play the Prolog bot versus the neural network. The then collected data from Connect Four games. This was used to train a neural network using SciKit. The purpose of this is purely educational and the results of the neural network is not relevant. A more proficient Connect Four solver could be built by other techniques.

## Trying It Out
To try out our project you first have to make sure that you have a way to run _Sicstus Prolog_ on your machine.
Compile and run the play.pl module to play versus the rule based system. The command **initiate.** will start a game.
To place tiles you can now use the commands **a.**, **b.**, **c.**, **d.**, **e.**, **f.**, **g.** which correspond to placing a tile in the A, B, C, D, E, F, G columns. 

## Rule based system versus a neural network
To see how a neural network might preform you can run our **loadnn.py** and then run **playvsmaya.pl**. For this to work you need to have the _SciKit_ and _Numpy_ modules installed. The loadnn.py module should be started in your command line with:
_py loadnn.py -i_ `MODELNAME`
The available models for now are: `memory.pkl`

## Training your own Neural Network
To train your own network, use one of the .txt files in the folder `Recorded Games`. Run _py neural.py -i_ `GAMEDATA`
In _neural.py_ you can get modify the properties of the SciKit neural network. Please use the information on: http://scikit-learn.org/stable/modules/generated/sklearn.neural_network.MLPClassifier.html

## Contact
For any issues or questions that might come up, please post it on the issue page or contact by email: anderze@kth.se