## Product Overview
- Player can walk
- Player can jump
- Map is completed
- Map has no holes
- Player can’t fell off the map
- Player can pick up objects
- Player can drop objects
- Map decorations

## Outline
The entire game was developed with visual studio and unity engine. Code is written in C# language.
In this iteration connection of unity objects and scripts allows player to walk, jump, pick up and drop
objects. All scripts are components of player object.
When player want to pick up an object, pick up script checks the layer and tag of that object. If it
matches, the “pick up” action is possible. Previously player’s ability to pick up object depended on that
object to has “PickUp” script component. This method had low performance and had to be replaced.
Map uses 3 different assets to create the current environment. They were downloaded from Unity
Library and put together in the scene. Map and it’s edges were checked to prevent player from felling off
the map. Also, player can’t see any holes or breaks in the ground.
Walking script calculates obstacles in front of the player, so when the obstacle is small player can
stepover it. Before player would block on every obstacle. It makes the movement more natural.
Map edges are blocked with invisible walls (plains) to prevent player from felling off the map.

## Concerns
We managed to get the game working very fast and the results are promising. Right now we just have to
improve the code and introduce more features to enrich the gameplay.
Here are some example issues of the game at the current stage:
- Map should be covered by walls in a better way. The temporary method is primitive and doesn’t
provide accurate way of setting borders.
- Jump should be progressive. Right now it is teleporting player up. It creates very bad first
experience of the gameplay.
- Map’s lightning could be improved to feel more natural.
- Due to changes and improvements of movement script, camera position and player’s shape, the
pick up script has some issues with initializing an instance of an object. We are currently working
on fixing this bug.
## Meeting product requirements
### Relaxing gameplay:
- Game doesn’t put any kind of pressure on the player. Scene includes assets such as sea, beach
and mountains to provide relaxing experience and view. This will be improved in later iterations,
as team is planning to introduce more features such as a relaxing music.
### Using game mechanics:
- Scene has objects such as apples, swords, rocks or benches. Scene is also small and that leaves
player with small area to move on. This encourages player to use objects that are around
him/her. Game also offers mechanics such as movement or picking up objects in a very
approachable way. It also encourages player to play with these mechanics.
### Player’s engagements:
- We put a lot of effort to provide the scene with as many interesting and diverse objects as it is
possible. High density of objects that player can interact with ensures high level of player’s
engagement. In later iteration this quality will be significantly improvee, as our team will provide
player with more interesting interactions.
###  Ability to create:
- This iteration gives player a limited ability to create new things. We realise this is an important
quality of our game that doesn’t exist yet. In future iterations we are planning to deliver this
quality as a set of fully developed features, that will provide player with a diverse set of
interactions and ability to create totally new things.