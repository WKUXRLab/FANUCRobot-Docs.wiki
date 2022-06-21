## Robot Joint Forward Kinematics
The robot setup in the project is illustrated by the following image:

![](https://github.com/WKUXRLab/FANUCRobot-Docs/blob/main/Images/RobotJoints.png)

All the 6 joints of the FANUC Robot are visible on this screenshot
### Class Parameters

These are all the variables used inside the class

|__Parameter__|__Type__|__Default Value__|__Description__|
|:---|---|---|---:|
|Axis|Vector3|NA| axis of rotation for the joint |
|StartOffset|Vector3|NA| degrees of rotation of the joint|
|MinAngle|float|NA| min angle rotation|
|MaxAngle|float|NA| max angle rotation |
|current|float| 0 | current angle of rotation|
|motion|float| 1.2f | velocity of the motion of the robot|
|speed|float| 0.35f | speed of the robot|
|testjointP|bool| false | moves the robot in the positive degree (use only for testing purposes)|
|testjointN|bool| false | moves the robot in the negative degree (use only for testing purposes)|
|stopRobotTemporarily|bool| false |limits the movement of the robot when colliding|
|robotTip|GameObject| robotTip | game object that references the last joint of the robot|
|RobotTipColliding|class| robotTipDetection | class reference to robotTipDetection|
|PositiveJointBool|bool| false | moves the robot in the positive degree (only accessible through buttons)|
|NegativeJointBool|bool| false | moves the robot in the negative degree (only accessible through buttons)|


### Methods
These are all the functions used for the FK class
|__Class__|__Method__|__Description__|__Key__|
|:---|---|---|---:|
|RobotJoint|getEuler()|returns a Vector3 with the local rotation of the joint| NA |
|RobotJoint|AxisPos()|rotates first joint in positive x axis by adding a float number (motion * speed) to the current rotation| A |
|RobotJoint|AxisNeg()|rotates first joint in negative x axis by substracting a float number (motion * speed) to the current rotation| D |
|RobotJoint|getEulerJoint()|sets the speed of the movement of the joint. It is controlled through the ScriptController| NA |
|RobotJoint|resetCurrent()|resets the degree rotation of the joint to 0 | NA |
|RobotJoint|setSpeed(float)|sets the speed value for the joint rotation (it only works during FK mode not in IK)| +% and -% |
|RobotJoint|getCurrentJoint()|returns the current joint rotation| D |
|RobotJoint|setCurrent(float)|sets the rotation of the joint| NA |
|RobotJoint|AddJointSpeed()|Adds 0.1 to the float speed (does not allow to get above 1) | NA |
|RobotJoint|SubstractJointSpeed()|Substracts 0.1 to the float speed (does not allow to get lower than 0) | NA |
|RobotJoint|PositiveJointCall(bool)|Rotates the joint in the positive direction | NA |
|RobotJoint|NegativeJointCall(bool)|Rotates the joint in the negative direction | NA |