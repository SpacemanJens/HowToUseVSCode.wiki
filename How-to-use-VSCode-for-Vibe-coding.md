Step 1:
Make a description of the most basic part of what you will like to develop. Her is my initial promt for the Space Stratego game:
```
Type of game and the technology to be used
Please make up the rules for a space Stratego game (like the board game) and then implement it in p5js. It must be a multiplayer game where two teams are playing against each other and it must use the p5party library for handing multiplayer functionality. Please make the code object oriented. Each Stratego character must e.g. be implemented as a class called Spacecraft. 

The code for connecting must be:
  partyConnect("wss://p5js-spaceman-server-29f6636dfb6c.herokuapp.com", "jkv-characterSelectionPocV1);

  shared = partyLoadShared("shared", {
  gameState: “GAME-SETUP”,
  });
  me = partyLoadMyShared({
    playerName: "observer",
  });
  guests = partyLoadGuestShareds();

Important: Only the client that is assigned to be the HOST must update the shared variable and the only shared variable must be the gameState. All other data must be include in the me variable or in local variables.

The game area
The screen width must be 2000 and the screen height 1200. The game area where the players can move around must have the upper left coordinate at 600x50 and it must have the size 1200x700. 

The character list
Outside the game area on the left hand side of the screen the Stratego characters for the team are displayed. The players on the blue team can see the characters for the blue team and the players for the green team can see the players for the green team. A character is represented by a circle with the name of the rank inside. There will therefore be 40 characters listed.  

Game states
GAME-SETUP: The player must enter a name. To start with no buttons will show. When the name has been entered, then a light blue and light green button will show. When the player has chosen a team by pushing the button, then the leading text for the text field, the text field and the buttons must be removed and the character list for the team will be displayed. The player must now choose a character. To start with only the flag can be chosen and the other characters are disabled. When the flag has been chosen, then the other characters are enabled. The list of characters on the left will therefore be populated with names of players on that team. When a character has been chosen by a player, then it is disabled for all the players. When a player on each team has chosen the Flag as a character, the client acting as a HOST will have a button with the text “Start game”. When clicking this the game state must change to IN-GAME state for all players. Players that have chosen a character in the GAME-SETUP state will have the character to move around in the game area. Players that have not chosen a character can choose one after the game has started.
IN-GAME: A Stratego character is represented by a circle to move around in the game area. The circle will not show the ranking before the first battle. The players on the blue team have blue circles and the players on the red team have red circles. The players can move freely aground on the game area including the flag. They cannot occupy the same space not even players on the same team. If two players on different teams touch each other, then there is a battle. The players that are in battle cannot move and their Stratego rank is revealed. After three second, the looser of the battle is removed from the game area and from the character list. If they have the same rank, then they are both removed and if the two flags battle, then the game has finished with a draw. The winner will continue but now with a revealed rank. When loosing a battle it is possible to choose a new character from the character list. If a player that is not the flag touches the flag from the other team, then the first team has won the game and the game state changes to GAME-FINISHED.
GAME-FINISHED: When a game has finished, then it is displayed to all players which team has won the game and it is possible for the HOST to start a new game.
```
This produced a working multiplayer game with login, character selection (Core command must be selected first), movement in the game area, battles and status messages:
<img width="433" alt="Screenshot 2025-04-17 at 05 39 45" src="https://github.com/user-attachments/assets/4aa43793-d5aa-4bc5-ba14-b6b9c43bfc81" />
<img width="998" alt="Screenshot 2025-04-17 at 05 40 47" src="https://github.com/user-attachments/assets/338399a4-5176-4976-a905-7d5fc8d25cf8" />
However, there was a design bug. The character list for selection was not shared between the players, when a player has lost a peace, it should disapear from the list for all the players on that team. Here is the interaction that solved it:
<img width="304" alt="Screenshot 2025-04-17 at 05 50 48" src="https://github.com/user-attachments/assets/c198503a-2585-4a75-ae5e-5954c64e7e9b" />
<img width="292" alt="Screenshot 2025-04-17 at 05 51 09" src="https://github.com/user-attachments/assets/77593960-9034-4451-9415-85074e9c5eb9" />
<img width="298" alt="Screenshot 2025-04-17 at 05 51 33" src="https://github.com/user-attachments/assets/cfa089ef-cce8-4996-b0fc-7dcef004d0f0" />
<img width="288" alt="Screenshot 2025-04-17 at 05 52 06" src="https://github.com/user-attachments/assets/85ba5e69-d695-40c4-999c-3a1cacb0acae" />

Here is another example fixing a bug:
<img width="300" alt="Screenshot 2025-04-20 at 07 45 10" src="https://github.com/user-attachments/assets/745b077f-56b0-40e2-a1b0-d91e3de04ff7" />
<img width="305" alt="Screenshot 2025-04-20 at 07 45 34" src="https://github.com/user-attachments/assets/94ab455a-ac06-4e5c-a04c-cf7d25cea907" />
<img width="1264" alt="Screenshot 2025-04-20 at 07 45 53" src="https://github.com/user-attachments/assets/de680628-662d-43c7-998d-026a9344a5f6" />

Does to do mistakes like humans do (Yes), but it is quick fixing them:
<img width="1255" alt="Screenshot 2025-04-20 at 08 02 11" src="https://github.com/user-attachments/assets/da738376-5efc-4cdc-9a4d-49223428e8a8" />

And after some vibe coding we have a working game:






