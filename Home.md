###  Welcome to the Connect Five Wiki!

## Navigation
### [1. Directory Structure](https://github.com/Vaneezeh/connect-five/wiki#directory-structure)
### [2. Major Classes and Methods](https://github.com/Vaneezeh/connect-five/wiki#major-classes-and-methods)
### [3. Extending Connect Five](https://github.com/Vaneezeh/connect-five/wiki#extending-connect-five)

## Directory Structure

* **_Connect 5 Project 5.py_** contains Python source code. 
* **_LICENSE_** is a text file containing the game's license. 

## Major Classes and Methods

The `create_board` method:
* Creates the board (9x10 grid) for the players to play on. 
   
The `drop_token` method:
* Drop the token at the row and col position the player chooses.
  
The `is_valid_column` method:
* Check to see if the spot the player chose is empty or not.
   
The `get_first_empty_row` method:
* Return the digit of the first empty row in the col the player chose to drop their token.

The `print_board` method:
* Print the board at its current position.
 
The `won` method:
* Checks to see if the player has 5 tokens in a row or not.

The `main` class:
* Allows players to alternate turns, and uses above methods to check if the win condition (5 tokens in a row) is achieved.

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


