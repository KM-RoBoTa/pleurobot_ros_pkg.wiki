To install RTAB-Map package please refer to [this link](https://github.com/introlab/rtabmap/wiki/Installation). I ran the following commands for my system:

`sudo apt-get install libsqlite3-dev libpcl-1.7-all libfreenect-dev libopencv-dev`

`sudo apt-get install ros-indigo-rtabmap-ros`

## Making a Map with RTAB-Map on Rviz

First, bring up the pleurobot in Gazebo through the following command:

1) `roslaunch pleurobot_ros_pkg pleurobot_gazebo.launch`

2) `roslaunch pleurobot_ros_pkg pleurobot_control.launch`

3) `rosrun pleurobot_ros_pkg tf_broadcaster`

4) `rosrun pleurobot_ros_pkg pleurobot_main`

To start map building, type:

5) `roslaunch pleurobot_ros_pkg pleurobot_rtabmap.launch`

Use RViz to visualize the map building process:

6) `roslaunch pleurobot_ros_pkg view_mapping.launch`

Then, use the remote controller (joystick) to drive the pleurobot around the world (you can add models to the gazebo environment, please refer to the Tips page), until you become satisfied with your map. 

Finally, save the map to disk:

`rosrun map_server map_saver -f <your map name>`

>**Note:** if you want to build the map, each time kill all the processes and run them again. Sometimes, you will not be able to publish and subscribe correctly.