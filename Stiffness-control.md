***
## ROS Topics:

### motion/isAwake

 * **Desc:** Publishes whether the robot has been awakened (Full stiffness, all joints, initial position).

 * **Type:** std_msgs::Bool

 * **Freq:** TopicSpinner (TBD)

***
## ROS Services:

### motion/wakeUp

 * [NAOqi](http://doc.aldebaran.com/1-14/naoqi/motion/control-stiffness-api.html#ALMotionProxy::wakeUp)

 * **Desc:** Awakes the robot (Full stiffness, all joints, initial position).

 * **Req:** std_srvs::Empty

 * **Res:** std_srvs::Empty

### motion/rest

 * [NAOqi](http://doc.aldebaran.com/1-14/naoqi/motion/control-stiffness-api.html#ALMotionProxy::rest)

 * **Desc:** Sends the robot to the rest position and switches off stiffness for all joints.

 * **Req:** std_srvs::Empty

 * **Res:** std_srvs::Empty

### motion/setStiffness

 * [NAOqi](http://doc.aldebaran.com/1-14/naoqi/motion/control-stiffness-api.html#ALMotionProxy::setStiffnesses__AL::ALValueCR.AL::ALValueCR)

 * **Desc:** Sets stiffness of a Nao joint chain or vector of chains for a value between 0.0f and 1.0f. 1 stiffness value sets all joints in the chain to that value. Vector with multiple stiffness values must be of equal length of the joint chain.

 * **Req:** {string[] names, float32[] stiffnesses}

 * **Res:** {bool res}

### motion/getStiffness
 * [NAOqi](http://doc.aldebaran.com/1-14/naoqi/motion/control-stiffness-api.html#ALMotionProxy::getStiffnesses__AL::ALValueCR)

 * **Desc:** Returns stiffness vector of a Nao joint chain with values between 0.0f and 1.0f, vector of length equal to the requested chain.

 * **Req:** {string[] names}

 * **Res:** {float32[] stiffnesses}