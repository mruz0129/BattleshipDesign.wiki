# Team and Title Details
This is the team that will be developing a game called Battleship for next couple of weeks.
![](wiki/BattleshipLogo.jpg)

## Team members:
1. Khaw Chee Horng
2. Vikgramm Yagambra Raja
3. Calvin Seling Lee
4. Kaviventhan Ananthan
***
# Overview of the Gameplay

Battleship is a turn-based strategy board game for two players. It is played on a board which consists multiple ruled grids with holes that could hold plastic pegs to record the player’s guess. Each player will deploy his/her ships of lengths varying from 2 to 5 grids secretly on the board. Players will take turns to call ‘shots’ at the opponent’s ships. The main objective of the game is to destroy all of the opposing player’s ships. In the next few weeks, we will be developing a computer game based on this well-known board game. Our game will have a simple yet comprehensive visual style. On the other hand, we will also be including a retro audio style for this particular game to enhance the player experience.
***

# Game Screens and Flow
## Game Flow Diagram:
![](wiki/gameflow.jpg)
1) Enters game
2) Choose to play with friend or random players. Able to change language and game format(Russian style or Classic Style).
3) Play the game
4) Once the game has ended user can chose to play again or quit.
## Enter game Screen:
![](wiki/Battleship_Design.PNG)
## Score
![](wiki/Battleship_UI_2.PNG)
The squares on the right of the right grid and the squares on the left of the left grid indicates the ships that have been hit(coloured red) and the ships that is remaining.
## End Game
![](wiki/Battleship_UI_3.PNG)
***

# User-Interface
## Starting of the Game
![](wiki/Battleship_UI_1.PNG)
When the game is accessed the image above will pop up. The left grid is your map and the right is the opponent map. The highlighted or blue colored boxes or cubes are your ship and their sizes. During this time the user can randomize the user ship placement or the user can choose it themselves.
## During Game
Once an opponent is found the image below will appear indicating it is your turn to pick a box.
![](wiki/Battle_Design.PNG)
Once you have chosen your box to attack if there is a ship in that box then the box will be edged and cross red in colour indicating you have hit their ship. If you never hit the ship then it will 'just show a dot in the box. Image below is an example of the following.
![](wiki/Battleship_UI_2.PNG)
## Lose or Win
![](wiki/Battleship_UI_3.PNG)
Once all the ship has been destroyed either your side or the opponent side the image above will appear indicating if you won or lost. Once the winner has been identified the user can choose to play again or quit.
## Language
The language setting allows the user to chose his or her preferred language.
![](wiki/Battleship_UI_5.PNG)
## Opponent
The images below allows the user to play against a friend or random players online. If the user chooses to play with a friends then the user have to send the link to his or her friend which will be provided.
![](wiki/Battleship_UI_4.PNG)
![](wiki/Battleship_UI_1.PNG)
***

# Gameplay

The Battleship game is played with 2 players, each with their own fleet of 5 different ships. Each of the player is required to place their own fleet on the 2D grid board(battlefield) with their own preferences, meaning that the both of the players is likely to have different position of their fleet on the battlefield. The position of the fleet is hidden to the opponent's view, which means that both of the players do not know the placement of the opponent's fleet. After placing the fleet on the battlefield, first player will given a chance to bombard any of the 1 square of the battlefield. If the first player hits a ship, he will score a point, if the first player misses, then he will not score any point. After the first player is done, player 2 will then given a similar chance to bombard the battlefield and the process repeats until one of the player chooses to quit the game or until the entire opponent fleet is destroyed. In addition to that, both of the players are not allowed to bombard the same position twice.

# Asset

The required assets for this Battleship game:
* A nice background image.
* A map of the battlefield 2D grid.
* Different images of for different kind of battleship.
* Background music when the players are playing the game.
* Sound effect of the game.(When the player bombard the battlefield, a ship is sunk, etc..)
* To be added if there is any additional features...