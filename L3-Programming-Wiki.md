For Programming L3 I will be making a game similar to Space Invaders but with a small twist. The usual goal of Space Invaders is to destroy all the meteors before they reach your ship but in my game, the meteors will be randomized and they can either end the game by hitting your ship directly and killing you or is enough meteors make it past your ship (bottom of the game) your health will deplete and if too many get past you can die that way and therefore losing. You can win by destroying enough meteors that your health doesn't empty and dodging all the meteors as to not be hit. I will include difficulty levels with more meteors spawning (randomized locations) therefore making it more difficult to win. There will be three difficulty levels, Easy, Medium and Hard.

The controls for the game will be the two arrows side arrows to move your player side to side to dodge meteors and lineup your shot. You will also use the Space Bar to shoot one bullet at a time to try and destroy oncoming meteors which you can do by hitting them with your projectile.

# The game's code will be broken into 4 separate codes.

- Game (HTML page)
- Player
- Bullet
- Enemy (meteors)

## Game

For the Game code, it will include the Variables and Const, it will also include the Images links for the player and meteors etc. The game code will also include the difficulty and Name prompt to determine the difficulty the player wants to play at and also the player's name/nickname etc. It will have the KeyPressed and KeyReleased statement and the function to create the meteors and have them spawning at random points on the X-axis along the top border of the game out of view. It will also include the code for the background and the window.onload function. It will also include the ColorRect function and the Bullet if statement that will teleport it back to the player's position on the X and Y axis if the bullet leaves the GameCanvas. the If statement if you lose or win the game (about health etc) and also the collision If statement between meteors and the player and between the bullet and the meteors. And lastly, function mainloop and size of the game canvas. This is what the game.html code should include.
The variables and const are but are not limited to:
- Playerwidth
- PlayerHeight
- PlayerYpos
- PlayerXpos
- Const LEFT_KEY: 32;
- Const RIGHT_KEY: *;
- Const SPACE_KEY: *;
- PlayerYspeed
- PlayerXspeed

## Player
For the player code, it will include, DrawPlayer and PlayerMovement, for example, it is an IF statement like IF RIGHT_KEYPRESSED if will then move the player according to the PlayerXSpeed it will move right on the X-axis. The meteor hit function will detect if the player is hit by a meteor and it will trigger a GameRun: False; which will end the game ending in the player's loss.

## Enemy/Meteor
For the enemy code, it will include the enemy move function and also the function to make the enemies and how many enemies will spawn depending on what difficulty is chosen by the IF difficulty easy and IF difficulty medium and IF difficulty hard functions. The enemy code will also include if the health is less than 0 then the game run will become false which ends the game resulting in the player's loss.

## Bullet
The Bullet code will include an IF function for the bullet's collision with the enemy/meteor, a function that makes a bullet to make the bullet which determines the size by using bullet size variables as well as using Ypos and Xpos to spawn the bullet to the player and ideally hide the bullet behind the player's image. it will also include a function to return the bullet to behind the player to be able to shoot again if the bullet misses an enemy and runs out of the game canvas height, there will also be an IF statement to make the bullet return to the player if it registers a collision (you shoot and hit the meteor) which will also get the enemy/meteor to disappear.





