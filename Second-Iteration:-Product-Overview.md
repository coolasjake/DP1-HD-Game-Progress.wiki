# Product Overview

Uses features of Iteration 1 except:
1. The inventory is unused.
1. Objects are 'held' by the player like in Skyrim.
- Many objects will play harmonious sounds when near the player.
- These objects can be picked up and moved to change the music dynamically.
- Interaction with objects is now more intuitive and free.
- The object which will be picked up if the button is pressed now changes color.
- The scene hierarchy is organized and easy to manipulate.
- A UI element indicates how far the player is from the nearest undiscovered item.
- The world now contains ambient sound effects.
- Player movement is greatly improved.

## Outline
Like in iteration 1, scripts are used to interact with the Unity engine in order to create the required interactions. Most behavior is controlled through script components of the player object, but now there are also scripts within each object that interfaces with the sounds and causes the objects to pulse in time with their tracks.
The scene has been cleaned up in order to make understanding the hierarchy and finding objects easier, and to make better use of parent/child features. The scene itself has also been improved in a number of small ways, such as removing unnecessary colliders from mushrooms and grass.
A UI element has been added which fills up and turns red when the player is close to an object to make finding them easier.
The movement, especially the jumping, has been greatly improved from a janky teleport-up then float-down, to more standard jumping physics, though with values that reflect the casual and relaxing feel of the game.

## Concerns
Though the core elements of the game are functioning, and adequately solve the problems they were trying to address, most of them lack polish and professionalism. Some examples are:
- the map (scene) has a lot of immersion-breaking gaps and clipping, and is not big enough to make exploring interesting.
- the musical items are still primitive cubes instead of interesting items.
- the game lacks any frameworks like a menu or saving system.

## Meeting product requirements
### Relaxing gameplay:
This has been maximized, with chill music and sound-effects like birds chirping, fire crackling and waves. There are still no specified goals or fail-states, although the hot-cold meter does suggest finding and collecting the items if the player is looking for something to do.

We realized that many features we were planning didn't contribute to this main goal, and have decided to cut some of them, and simplify others in order to have a more cohesive experience:

### Object Interaction:
Objects can still be picked up and moved around, however the inventory system and any object creation have been completely removed in favor of simple one-click interactions. Manipulating objects with buttons was also skipped, since the objects can be maneuvered more intuitively by pushing them against terrain, and the extra buttons add complexity and stress.

### Home Base:
The goal of adding a base was postponed in this iteration since we discovered it would take far too much time to make something of satisfactory quality. Effort has instead been made to make areas of the map special and intimate like the base would have been, by adding atmospheric sound-effects to the fires, the forest, and a bench next to the ocean.
