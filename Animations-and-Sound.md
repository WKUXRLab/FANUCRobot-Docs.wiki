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
The purpose of this script is to delay the sound recording so that it begins once the animation starts. To achieve this please take a look at the screenshot below

### 