"Changes in testing"

# Changes
* Code made more compact and scalable for future changes.
* Instead of the alien having a random speed every game the alien now speeds up the more points you get.
* Instead of the alien having a random shoot time the alien now shoots periodically and gets faster the more points you get.
* Pausing the game will now display "Paused" on screen.
* The alien will now randomly choose to go either left or right at the start of a round instead of only going right.
* Points text color changed to cyan to make it stand out more.
* Default game text colors are now cyan. Made win and lose text more vibrant to match with the default color.
* Added a box to contain end-of-game texts.

# Bug fixes
* Trying to collide with the enemy bullet after the enemy died no longer gives the "Draw" message. (The enemy bullet went invisible and stopped.)
* "You win", "You lose", "Draw" and "Press R to restart" texts are now center aligned.