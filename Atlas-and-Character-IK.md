#Atlas and Character IK

## Optimization 

Throuhghout the different build for this project, a lot of optimizations have been done to improve the performance of it.

One of the most important ones is the elaboration of Atlas Textures for complicated Objects. This type of optimization does not require as much memory allocation and RAM usage as typical textures. You can see an example of it below:

![](https://github.com/WKUXRLab/FANUCRobot-Docs/blob/main/Images/robot-textures2.jpg)

This also allows the developers to minimize the time they spend setting up the materials and textures for such assets. There is only one material to create and selecting the textures is very straightforward.

## Character IK

To make Guy more believable, it has an IK constrain that follows the player, this means that Guy will always face the player even when it is playing an animation. This was done by setting up the Guy's rig to Humanoid, allowing IK bypass in the animation controller and using an IK Character Manager Script.

![](https://github.com/WKUXRLab/FANUCRobot-Docs/blob/main/Images/CharacterManagerIK.png)

This script allows Guy to face at some location with his head or hand. It can be disabled during runtime and using Unity's built in functionalities