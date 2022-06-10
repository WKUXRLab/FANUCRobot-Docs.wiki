## Robot Inverse Kinematics (IK Manager)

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


### Methods
|__Class__|__Method__|__Description__|__Key__|
|:---|---|---|---:|
|InteractableObject|OnCollisionEnter(Collision)|checks if the object is colliding by both sides| NA |
|InteractableObject|OnCollisionExit(Collision)|checks if the object is still colliding by both sides | NA |
|InteractableObject|OnTriggerExit(Collider)|sets TriggerI = false | NA |
|InteractableObject|getTriggerStatus()|returns status of the trigger| NA |