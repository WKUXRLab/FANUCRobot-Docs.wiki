## Robot Inverse Kinematics (IK Manager)

### IK Script Set up
There are three main parts of the IK Script

|__Parameters__|__Type__|__Default Value__|__Description__|
|:---|---|---|---:|
|TargetTransform|Transform| Reference to Target| reference to the transform values of the IK target |
|Joints|RobotJoint[]|NA| list of joints (gameobjects using the robot joint sript) |
|Robot Tip|GameObject| robotTip | game object that references the last joint of the robot|

![](https://github.com/WKUXRLab/FANUCRobot-Docs/blob/main/Images/IKManagerScreenShot.png)

### Class Parameters
|__Parameters__|__Type__|__Default Value__|__Description__|
|:---|---|---|---:|
|TargetTransform|Transform| NA | reference to the transform values of the IK target |
|Joints|RobotJoint[]|NA| list of joints (gameobjects using the robot joint sript) |
|Angles|float[]| NA | list of angles of all the joints of the robot|
|SamplingDistance|float| 5f | distance sample for the grdient  |
|LearningRate|float| 100f | rate of tries that the system will use to get to the location |
|DistanceThreshold|float|  0.0001f | Distance at which the IK system will stop |
|IKToggle|bool| NA | switches between IK and FK systems |
|JointsSpeed|float| 0.35f | speed of the joints |
|SetIKSwitchVar|bool| false | sllows the Robot to switch to IK  |
|SetSpeedUPVar|bool| false | increases the speed of all the joints in FK |
|SetSpeedDOWNVar|bool|  false | decreases the speed of all the joints in FK |
|stopRobotTemporarily|bool| false |limits the movement of the robot when colliding|
|robotTip|GameObject| robotTip | game object that references the last joint of the robot|
|RobotTipColliding|class| robotTipDetection | class reference to robotTipDetection|
|SafetyButtonEnabbled|bool| false | if true disables all the functionalities of the robot |
#### Unity Events
|__Variables__|__Type__|__Default Value__|__Description__|
|:---|---|---|---:|
|IKToggleRobot|UnityEvent| NA | Event for IK Toggle|
|AddJointsScSpeed|UnityEvent| NA | Event For Increasing Speed|
|SubsJointsScSpeed|UnityEvent| NA | Event For Decreasing Speed |

### IK Solution
The IK Solution implemented in the project for the robot uses a __Gradient Descent__ approach. This algorithm is a trial and error approach. All the joints of the robot will work together to reach a location. But the entire IK system will try different rotation configurations for the joints of the robot until it reaches the IK Target. The image below illustrates how the algorithm starts far away from the desired location and works its way out until it raches the desired target.
![](https://github.com/WKUXRLab/FANUCRobot-Docs/blob/main/Images/GradientDescent.png)

It is important to keep in mind that this type of solution requires the project to go through several iterations to reach the IK target. While the algorithm will reach the IK location it will not be exactly in the same spot. Therefore it might reach 2 possible solutions that are both sufficient to solve the task and it will switch between both of them. If this happens, I suggest adjusting the __DistanceThreshold__.

This solution was originally proposed by Alan Zucconi https://www.alanzucconi.com/

### Methods
|__Class__|__Method__|__Description__|__Key__|
|:---|---|---|---:|
|IK_Manager|AddJointSpeed()|Adds Speed to All joint including the IK Manager that keeps a record| NA |
|IK_Manager|SubstractJointSpeed()|Substracts Speed to All joint including the IK Manager that keeps a record | NA |
|IK_Manager|OnTriggerExit(Collider)|sets TriggerI = false | NA |
|IK_Manager|getTriggerStatus()|returns status of the trigger| NA |