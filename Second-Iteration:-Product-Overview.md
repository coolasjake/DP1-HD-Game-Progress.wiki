# Product Overview

- Features of Iteration 1 except:
1. The inventory is unused.
1. Objects are 'held' by the player like in Skyrim.
- The map contains an obvious 'base' for the player at the center.
- There are a variety of interesting objects to pick up.
- Some objects will play harmonious sounds when near the player.
- The scene hierarchy is organized and easy to manipulate.
- A UI element indicates how far the player is from the nearest undiscovered item.
- Interaction with objects is now more intuitive.

## Outline
Like in iteration 1, scripts are used to interact with the Unity engine in order to create the required interactions. Most behavior is controlled through script components of the player object, but now there is also a music-controller, and scripts within each object that plays sounds in order to interface with the controller.
The scene has been cleaned up in order to make understanding the scene and finding objects easier, and to make better use of parent/child features. The scene itself has also been improved in a number of small ways.
The musical objects use audio-source components to emit sounds, and have been set to have diminishing volume based on distance.
Objects can now be rotated using the scroll wheel to make them easier to place neatly.
The scene now contains a 'base', which is a comforting structure with lots of even surfaces for the player to place objects on.


