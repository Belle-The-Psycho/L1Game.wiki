What is the game? - Flappy Bird

How do you win/lose? - You have to get as far as you can without coming in contact with the pipes. You lose when you hit a pipe. You can't win, you have to beat a previous highscore you gained.

Variables  

playerXpos, playerYpos, playerSize(Const) 

playerXspeed, playerYspeed 

 

gameRun = true // this is for running game and game over 

 

Array  

Enemies (hold multiple objects for enemy info) 

 

Object  

enemy 

Enemy variables 

 

enemyXpos,enemyYpos, 

enemySize,enemyXspeed 

,enemyYspeed 

 

Events 

Keydown // runs keyPressed function  

Keyup // runs keyPressed function 

 

Functions  

Mainloop // runs 60times per second basic runs game 

//if gameRun == true then run all functions inside it 

 

// if gameRun is false then display endgame score and username 

 

playerMove 

// if keypressed == true (eg spacebar) 

Then change playerXpos by playerXspeed 

// same applies for vertrical movement by playerYpos and player Yspeed changes needed 

 

makeEnemy 

// get all enemy variables 

// create enemy object that holds variables 

// push enemy object into enemies array 

  

drawEnemies 

//forEach loop through enemies array and draw using colorRect function 

 

enemieMove  

//forEach loop through enemies array moving changing x and y pos 

// if enemy is out of bottom edge of canvas then move back to top and move down the screen again  

// if touching player then set gamerun to false 

 

 

colorRect 

// draws rectangle gets x,y,w,h, color  


Functionality = ensuring that the program functions consistently in all cases without bugs or ambiguity. This is to ensure the users can all consistently get the most out of the experience when using a game or program. I provided and written instructions alongside the gameCanvas so users know the keys and the goal of the game. I also testing every stage of the game to ensure all bugs were fixed by the time the game was completed. 




 
