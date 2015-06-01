# Camera Calibration

There are two steps in calibrating the cameras:

1. [3D Calibration](##3D Calibration) allowing you to measure physical distances with the camera
2. [Color calibration](##Color calibration)  enabling you to segment the image in separate pixel classes

The 3D calibration should be performed at least once for each camera of the Nao. Color calibration should ideally be performed before each game.

##3D Calibration

The 3D camera calibration fully utilizes the ROS image pipeline and so the image-pipeline package should be installed . Once Edante is running on the robot, make sure that the published images from the Nao are in the RGB color space

    > rosservice call /camera/set_color_space 4

### Top camera calibration

Set the top camera to be active

    > rosservice call /camera/set_active_camera 0

Then on the computer used for calibrating run

    > rosrun camera_calibration cameracalibrator.py --size 8x6 --square 0.05 image:=/camera/image camera:=/camera/top

### Bottom camera calibration

Set the bottom camera to be active

    > rosservice call /camera/set_active_camera 1

Then on the computer used for calibrating run

    > rosrun camera_calibration cameracalibrator.py --size 8x6 --square 0.05 image:=/camera/image camera:=/camera/bottom

Make sure to adjust the board size and dimensions according to your board. Return the color space of the images to the default one

    > rosservice call /camera/set_color_space 0

##Color Calibration

As long as your ROS_MASTER_URI is pointing to the roscore of the robot, all you need to do is run the color calibration tool on the computer

    > rosrun camera_color_calibration camera_color_calibration

After you have created the desired color table send it to the robot with the 'Send' button. Note that only one color table is needed for both cameras. However if you want to verify the results on the other camera you can change the active camera by calling the 'set_active_camera' service on the robot.

That's it! Now the cameras are fully calibrated.

