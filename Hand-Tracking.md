## Oculus SDK

During the training levels, the hand tracking is handled through Oculus SDK. This decision was made to allow a accurate and fast tracking of the hand and collisions. All the buttons included in this part of the level were done using the BigRedButton prefab. The prefab calls different functions of the robot through the Interactable Unity Event Wrapper. We also modified the content of the prefab so that the shape of it is squared and includes the names of the buttons.
![](https://github.com/WKUXRLab/FANUCRobot-Docs/blob/main/Images/TP.png)


It is very important for the collision detection of the buttons to verify the values in the ___Poke Interactable___ Script. Through testing, we found the optimized values are:

|__Parameter__|__Type__|__Recommended Value__|__Description__|
|:---|---|---|---:|
|Max Distance|float|0.2| maximum distance at which the collision of the finger will be detected |
|Enter Hover Distance|float|0.05| distance at which the button will change color indicating that the player is about to press that button|

In the past there were issues with custom made buttons. They usually did not follow the hand and detected collisions with other objects. Therefore it is recommended to use the prefab instead to avoid  any issues. But you can also try your own solution if you want to. The scripts from the robot will still work with any type of solution to the buttons as long as you call the same functions

## MRTK

![](https://github.com/WKUXRLab/FANUCRobot-Docs/blob/main/Images/MRTK_example_hand.png)

While the player is taking quizzes and changing settings. They will be using the MRTK solution for the hand tracking. The main reason we decided to use MRTK was due to the different types of tools it offered for the User Interface.

MRTK and the Oculus SDK do not work if they are in the same scene. Therefore we use the ___Switch___ script to indicate the next level.
The player does not spawn until the scene starts. Therefore most of the objects in the scene are not instantiated until runtime. A keyboard emulator is included during the MRTK scenes, so you can test it without your headset.
We included a couple of scripts for the menus, if you would like to read them please to go the user interace page in this Wiki.

## Recommendation for both development kits
- The line of xml:
```
<meta-data android:name="com.oculus.handtracking.version" android:value="V2.0"/>
```
Was added to the Android manifest to force the Oculus to use the second version of hand detection
- The only type of collisions detected are the one done with the index finger.
- Adding too many Post Processing effects increases input latency so it is recommended not to use them.
- The player can swtich to controllers, but only the training levels will work propperly.