## Robot Joint Forward Kinematics

### Class Parameters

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

|__Class__|__Method__|__Description__|__Key__|
|:---|---|---|---:|
|RobotJoint|getEuler()|returns a Vector3 with the local rotation of the joint| NA |
|FirstJoint|RotatePositiveX_Joint1()|rotates first joint in positive x axis by adding a float number (motion * speed) to the current x position| A |
|FirstJoint|RotateNegativeX_Joint1()|rotates first joint in negative x axis by substracting a float number (motion * speed) to the current x position| D |
|FirstJoint|setSpeed(float)|sets the speed of the movement of the joint. It is controlled through the ScriptController| NA |
|FirstJoint|getCurrentJoint1()|returns the local rotation of the Joint | NA |
|FirstJoint|setCurrent(float)|sets the current value for the joint rotation (it is useful to reset the value when changing from IK to FK)| I |