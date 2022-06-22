# Animations and Sound

## Guy animations

Guy's expressions were animated using live link face using Unreal Engine 4 and and Iphone with the app

You can download it here https://apps.apple.com/us/app/live-link-face/id1495370836

Alan was recorded through an iphone and the blendshapes were automatically calculated though the app. Then, after recording the entire scripts certain keyframes of the animation such as the eyes rotation were deleted to make sure that Guy looks to the player instead of reading the script and looking down.

After Cleaning the keyframes, the animation was retargeted to an entired version of guy that will be exported into Unity

## Sound

All the voice recording were done through Audacity and Alan was again our voice actor.

Every other sound effect during the gameplay belongs to Oculus SDK or was edited with DaVinci Resolve

## Synchronization

To synchronize the animation of Guy with his voice, the project uses 2 scipts:

### Guy Animation Set
The purpose of this script is to delay the sound recording so that it begins once the animation starts. To achieve this please take a look at the screenshot below:

![](https://github.com/WKUXRLab/FANUCRobot-Docs/blob/main/Images/GuyAnimationSetSS.png)

To use this script, Guy need to have an animator component, a Audio source and The script with a reference to the audio clip.
The animation state variable is optional in case Guy Animator has a tree with an integer parameter

While pause Anim does pause the animation of Guy, it does not pause the audio.


### Play Audio & Delay Animation
Both of these scripts work in the opposite way of Guy Animation Set
Here Play Audio is a sequence of audio clips played one after another. The developer has to specify the values of the delay between audio clips and reference them in the script
Delay Animation takes care of giving the audio clips a few seconds before that animation starts. The developer has to specify the amount of delay before the animation and the name of the animation. This name has to be an state name inside the Animator Controller Tree

![](https://github.com/WKUXRLab/FANUCRobot-Docs/blob/main/Images/DelayAnimationGuySound.png)

![](https://github.com/WKUXRLab/FANUCRobot-Docs/blob/main/Images/DelayAnimationGuy.png)

The Play Audio Script is assigned to a previous version of Guy that wont be rendered, while the Delay Animation Script is assigned to the newest version of Guy that contains the new animations

The project levels with Play Audio script also have a Guy Animation Set so that the first Audio is played.