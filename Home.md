Welcome to the ros_sdp wiki!

## Installation

### Create Workspace
On terminal `#1`:
```
$ source /opt/ros/jade/setup.bash
$ mkdir -p ROS/sdp_ws/src
$ cd ROS/sdp_ws/src
$ catkin_init_workspace
$ cd ../
$ catkin_make
$ source devel/setup.bash
$ echo $ROS_PACKAGE_PATH
/afs/inf.ed.ac.uk/user/s12/s1215573/ROS/sdp_ws/src:/opt/ros/jade/share:/opt/ros/jade/stacks
```

### Add `sdp_ros` package

On terminal `#1`:
```
$ cd src/
$ git clone git@github.com:edran/ros_sdp
$ cd ..
$ catkin_make
```

### Start ROS

On terminal `#2`:
```
$ source /opt/ros/jade/setup.bash
$ roscore
```

### Start listener

On terminal `#1`:
```
$ source /opt/ros/jade/setup.bash
$ cd ROS/sdp_ws
$ source devel/setup.bash
$ export ROS_MASTER_URI=http://$HOSTNAME:11311/
$ rosrun ros_sdp get_data.py
```

### Start publisher

On terminal `#3`:
```
$ source /opt/ros/jade/setup.bash
$ cd ROS/sdp_ws
$ source devel/setup.bash
$ export ROS_MASTER_URI=http://$HOSTNAME:11311/
$ rosrun ros_sdp pub_data.py
```