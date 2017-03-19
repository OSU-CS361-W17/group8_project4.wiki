Author: Bruce Garcia

As a player, I would like to select the difficulty of the game so that I can challenge myself since I have played battleship before.


### Conversation:
- The player will have the option to select between easy or hard.
- This will be placed at the bottom of the game.
- There will be a button to confirm the selected difficulty. 

### Confirmation:
1. Click the “Difficulty” button.
2. Select between easy or hard.
3. Then click the “Confirm” button. 

----------------------------------------------------------------------------------------------

Author: Joshua Lioy

As a player I would like the hard difficulty setting to randomly place the computer ships so that each game will be different from the last.

### Conversation
- When the player selects the hard difficulty option they will automatically change the ship placement from static to random.

### Confirmation
- This can be tested in the backend by writing jUnit tests for the computer ship placement class.

----------------------------------------------------------------------------------------------

Author: Tsewei Peng

As a player, I would like the hard difficulty setting computer AI to fire randomly at the player so that each game will be more interesting.

### Conversation
- When the user selects a coordinate to fire, the computer AI will fire at player randomly.
- By random, it will not follow a certain guideline when fires, but will fire at distinctive coordinate points.

### Confirmation
- This can be tested by having a user to try playing it and see if the computer is indeed randomly firing at players.
- Also, it can be confirmed by adding test cases in JUnit tests to ensure the function runs smoothly without any bugs