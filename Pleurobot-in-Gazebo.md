## How to run it on Gazebo

1) Open a terminal and run:

`roslaunch pleurobot_ros_pkg pleurobot_gazebo.launch`

Note that you need to wait untile the ros_control is loaded.

2) Open another terminal and launch the file for the internal PID controller:

`roslaunch pleurobot_ros_pkg pleurobot_control.launch`

3) In another terminal run the following node in order to see the robot walking:

`rosrun pleurobot_ros_pkg pleurobot_main`