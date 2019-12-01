# # Welcome to the Connect Five wiki!

## Navigation
### [1. Directory Structure](https://github.com/Vaneezeh/connect-five/wiki#directory-structure)
### [2. Major Classes and Methods](https://github.com/Vaneezeh/connect-five/wiki#major-classes-and-methods)
### [3. Extending Connect Five](https://github.com/Vaneezeh/connect-five/wiki#extending-connect-five)

## Directory Structure

* **_Connect 5 Project 5.py_** contains python source code. 
* **_LICENSE_** is a text file containing the game's license. 

## Major Classes and Methods

## Extending Connect Five

### There are a number of ways you can extend Connect Five to enhance existing features or to create a more personalized user experience. 
### Option 1: Change the GUI color palette
* You can do this by changing the global variables that represent the current board colors.
* Change the rgb code (the 3 numbers in the bracket that are stored in the current global variables) to the color you'd like. 
* To find the code for your desired color, Google "[Your desired color] rgb code".
* Set the global variable to the new code.
### Option 2: Change the board size
* You can do this by changing the global variables that represent the current row and column count. 
* Edit the user prompts to reflect the new changes you've made in line 92 and line 104 in the Connect 5 Project.py file
* Editing the win condition in such a way that it dynamically reflects/adjusts to the user's chosen row/column dimensions. 
### Option 3: Implement an AI opponent
* You can add an AI player by following the instructions on Towards Data Science, a popular blog that walks through the logic behind creating a Connect Four AI.
* Using [minimax algorithms](https://www.geeksforgeeks.org/minimax-algorithm-in-game-theory-set-3-tic-tac-toe-ai-finding-optimal-move/) are a common way for AI opponents to choose the best possible token dropping combination to win in any possible game state and can aid in implementing an AI with escalating difficulty. 
* Modify [the instructions](https://towardsdatascience.com/creating-the-perfect-connect-four-ai-bot-c165115557b0) to adapt to Connect Five.
### Option 4: Add token falling animations
* You can animate tokens falling using built in pygame modules.
* More details [here](https://loctv.wordpress.com/2016/10/12/simple-animation-in-pygame/)


