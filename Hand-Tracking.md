## Oculus SDK

During the training levels, the hand tracking is handled through Oculus SDK. This decision was made to allow a accurate and fast tracking of the hand and collisions. All the buttons included in this part of the level were done using the BigRedButton prefab. The prefab calls different functions of the robot through the Interactable Unity Event Wrapper. We also modified the content of the prefab so that the shape of it is squared and includes the names of the buttons.
![](https://github.com/WKUXRLab/FANUCRobot-Docs/blob/main/minionrobot.png)

In the past there were issues with custom made buttons. They usually did not follow the hand and detected collisions with other objects. Therefore it is recommended to use the prefab instead to avoid  any issues.

## MRTK