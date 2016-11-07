**1)** Please change the relative paths in .cpp files according to your workspace directory. 

**2)** if you get the following errors:

> Error [Plugin.hh:156] Failed to load plugin libhector_gazebo_ros_gps.so: libhector_gazebo_ros_gps.so: cannot open shared object file: No such file or directory

> Error [Plugin.hh:156] Failed to load plugin libhector_gazebo_ros_imu.so: libhector_gazebo_ros_imu.so: cannot open shared object file: No such file or directory

after running `roslaunch pleurobot_ros_pkg pleurobot_gazebo.launch` open a terminal and do the following:

`sudo apt-get update`

`sudo apt-get install ros-indigo-gazebo-ros-pkgs ros-indigo-gazebo-ros-control`

**3)** if you want to do the mapping, please change the types of `j_tail` and `j_tailBone` in the .xacro files to fixed ones.

**4)** You can have access to different models via http://gazebosim.org/models. If you want to add the models to ~/.gazebo/models, you need to download the model. For instance, if you want to download kitchen_dining model, open a terminal and run:

`wget http://gazebosim.org/models/kitchen_dining/model.tar.gz`

then:

`tar xvf model.tar.gz -C ~/.gazebo/models`