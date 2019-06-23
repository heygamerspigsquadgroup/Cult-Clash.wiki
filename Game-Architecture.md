# Cult-Clash Game Architecture

## Features
* Keyswapping
* Rune collecting 
* Multiplayer
* Racing 
* Pixel 

## Art Direction
* Cohesive colors
* Simple sprites

## Technical
### Client-Server
#### Client

#### Server
* Authoritative server keeps track of all data including player position, player rune set, player controls

## Mechanics
### Core Mechanics
* Grabbing and throwing objects
* Swapping keybindings for

### Win condition
* A player must fill their rune slot with the required keys to summon their god and win.

### Game Manager
The game manager checks for states that lock the game and resolve them. Also, the game manager handles rune spawning.

#### Special cases
* A game is in a locked state if no one can win because everyone has someone else's key that they need. 

### Players
* Players can grab/throw, jump, drop (when on a platform), go left, and go right.
    * Grabbing/Throwing
        * Players can grab runes and other players if they aren't holding anything. 
        * If a player is holding something when they are grabbed, they drop whatever they (the holdee) were holding where the holder is once they are thrown. A player once grabbed will be freed if they aren't thrown within 5 seconds.
        * Players can only throw if they are holding something. The throw in the direction they are looking (left or right)  
        * Grab and throw are the same button
    * Jump
        * Single jump only
    * Drop
        * If a player is on a platform and drop, they will drop through the platform.

### Runes and Rune Slots
#### Runes
* Spawning
* Runes should exist within certain "bags" of: A-F,G-M,N-S,T-Z and then 1-0, and any 'lowercase' symbols (uppercase is same keyboard key, so no need)
* For the first 4 bags, spawn in chunks pulling out from the each bag for 4 keys spawned around the map, one for each quadrant for fairness.
* These spawn if 30 seconds have passed from last spawning cycle, or if there are no keys held or on the map
once we've done this spawning 4 times, we are done
players are assigned a "horror rune" which will be connected to one of the symbol keys (the 5th bag), each of these spawn in the center of the map near the ritual at the beginning of the game.
As a bonus, each of these symbols (or sets of them) can be associated with different horrors. Would give something new for each player to explore, but not necessary for this story

#### Runes Slots
##### Key
* The rune slot's player has their keybinding changed  

##### Valid Key
* When a valid key is thrown into a matching rune slot, the key will build up to that player's god.

##### Invalid Key
* 
