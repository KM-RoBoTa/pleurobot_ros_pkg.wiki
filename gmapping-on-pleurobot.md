The gmapping package provides laser-based SLAM (Simultaneous Localization and Mapping), as a ROS node called slam_gmapping. Please refer to [this link](http://wiki.ros.org/gmapping) for more information.

To run the pleurobot with gmapping package please follow the following steps.

1) `roslaunch pleurobot_ros_pkg pleurobot_gazebo.launch`

2) `roslaunch pleurobot_ros_pkg pleurobot_control.launch`

3) `rosrun pleurobot_ros_pkg tf_broadcaster`

4) `rosrun pleurobot_ros_pkg pleurobot_main`

5) `rosrun gmapping slam_gmapping`