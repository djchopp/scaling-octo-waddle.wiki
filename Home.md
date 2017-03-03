#Jackal Floor Mapper:

__Required Packages__
* [xacro](http://wiki.ros.org/xacro)
* [gmapping](http://wiki.ros.org/gmapping)
* [jackal-simulator](http://wiki.ros.org/jackal_simulator)
* [jackal-desktop](http://wiki.ros.org/Robots/Jackal)
* [sicktoolbox](http://wiki.ros.org/sicktoolbox)
* [sicktoolbox_wrapper](http://wiki.ros.org/sicktoolbox_wrapper)
* [rosbag](http://wiki.ros.org/rosbag)


## Building the Package
If you are building on the jackal, the ```JACKAL_URDF_EXTRAS``` is already set to ```/home/rsestudent/SICK.urdf``` . However if you are building locally (not on jackal), you will need to set this before building the package. To set this to your home directory use ```export JACKAL_URDF_EXTRAS=~/SICK.urdf``` , this will mimic the setting on the jackal. After this is set, use ```catkin_make``` in the workspace directory.


## Functional Overview:

### Viewing URDF in Rviz with Laser Data:
To view the jackal with laser model in rviz, you need to set the ros master to the jackal ( ```source remote-jackal3.sh``` ). The jackal needs to be connected to the network. SSH into the jackal and run ```roslaunch drive_jackal test_lms.launch``` to start the laser data. You also need to have the drive_jackal package sourced locally (and also connected to the network). After this, you can run ```roslaunch jackal_viz view_robot.launch``` and then add the scan topic manually.

##### TLDR from scratch to view URDF and Laser Data:
* Turn on Jackal
* Make sure both the Jackal and your computer are on the network
* SSH into the jackal ```ssh rsestudent@jackal#``` (replace '#' with the number of the jackal being used)
* Clone the repo ```git clone https://github.com/djchopp/scaling-octo-waddle.git``` (if not already done)
* CD into the workspace ```cd scaling-octo-waddle/lab5_ws/```
* Delete any previous URDF file ```rm /home/rsestudent/SICK.urdf```
* Make the package ```catkin_make``` (if not already done)
* Reboot jackal, re-ssh in, cd to the workspace directory
* Source the workspace ```source devel/setup.bash```
* Start the launch file ```roslaunch drive_jackel test_lms.launch```
* __In a new terminal__ on your computer (not jackal), source the remote ROS Master script ```source remote-jackal#.sh``` . Replace '#' with the number of jackal. It is assumed you already have the remote-jackal#.sh script that is configured for the jackal you want to set as master.
* Export a place to put the urdf ```export JACKAL_URDF_EXTRAS=~/SICK.urdf```
* Clone the repo ```git clone https://github.com/djchopp/scaling-octo-waddle.git``` (if not already done)
* CD into the workspace ```cd scaling-octo-waddle/lab5_ws/```
* Delete any previous URDF file ```rm ~/SICK.urdf```
* Make the package ```catkin_make``` (if not already done)
* Source the workspace ```source devel/setup.bash```
* Start the launch file ```roslaunch jackal_viz view_robot.launch```
* Manually add "scan" topic to rviz

### Running the Autonomous mapper
To run the autonomous mapping program on the jackal, make sure that the jackal is connected to the network. Then ssh into the rsestudent account. Use ```screen``` to keep the terminal alive if wifi drops out. Then source the workspace. This is located in ```/home/rsestudent/EE5900_P5G2/scaling-octo-waddle/lab5_ws/``` and can be sourced using ```source devel/setup.bash``` . Now simply run ```roslaunch drive_jackel drive_jackel.launch``` and the program should start momentarily. The program is set to run for 7 minutes. After this time it will kill the node, and end the rosbag.

##### TLDR from scratch to run Autonomous Mapper:
* Turn on Jackal
* Make sure both the Jackal and your computer are on the network
* SSH into the jackal ```ssh rsestudent@jackal#``` (replace '#' with the number of the jackal being used)
* Start screen ```screen```
* Clone the repo ```git clone https://github.com/djchopp/scaling-octo-waddle.git``` (if not already done)
* CD into the workspace ```cd scaling-octo-waddle/lab5_ws/```
* Make the package ```catkin_make``` (if not already done)
* Source the workspace ```source devel/setup.bash```
* Start the launch file ```roslaunch drive_jackel drive_jackel.launch```

### Generating the map
Gmapping did not appear to be installed on the jackal, so you will need to copy the ```nav.bag``` generated in the [drive_jackal/bags](https://github.com/djchopp/scaling-octo-waddle/tree/master/lab_5_ws/src/drive_jackal/bags) directory into the same filename and same location on your local computer. After this, source the drive_jackal package. It is suggested to use gmapping with modified parameters, a launch file has been generated for this exact operation. It can be run using ```roslaunch drive_jackal filter_replay_jackal.launch``` . During this time, it will playback the rosbag in real time and generate a map. The map will be saved to ```drive_jackal/maps/newMap.pgm``` and ```drive_jackal/maps/newMap.yaml``` . You can also view the map generation in real time using ```rosrun rviz rviz``` and manually adding the "map" topic.

##### TLDR from scratch to generate map:
* Turn on Jackal
* Make sure both the Jackal and your computer are on the network
* In a terminal on your computer (not jackal)
* Export a place to put the urdf ```export JACKAL_URDF_EXTRAS=~/SICK.urdf``` (Needed for cmake build process, not actual map building)
* Clone the repo ```git clone https://github.com/djchopp/scaling-octo-waddle.git``` (if not already done)
* CD into the workspace ```cd scaling-octo-waddle/lab5_ws/```
* Make the package ```catkin_make``` (if not already done)
* Source the workspace ```source devel/setup.bash```
* Connect to jackal using an ftp client (like ubuntu connect to server); Use address ```sftp://jackal#``` where # is the number of the robot being worked on.
* Copy ```scaling-octo-waddle/lab5_ws/src/bags/nav.bag``` from the jackal into the same directory/filename on you computer (not jackal).
* Start the launch file ```roslaunch drive_jackal filter_replay_jackal.launch```
* The map will be saved to ```scaling-octo-waddle/lab5_ws/src/drive_jackal/maps/newMap.pgm``` and ```scaling-octo-waddle/lab5_ws/src/drive_jackal/maps/newMap.yaml```


## In Depth Descriptions:

### URDF:
A URDF model has been created that models both the lidar mount, and the [LMS291](http://sicktoolbox.sourceforge.net/docs/sick-lms-technical-description.pdf) lidar. Both the lidar mount and [LMS291](http://sicktoolbox.sourceforge.net/docs/sick-lms-technical-description.pdf) are modeled as stl's that are oriented to the correct position and given mass/inertial properties via a ```.urdf.xarco file```. The required ```.urdf``` file will be generated as part of the package build process (takes place in  drive_jackal [CMakeLists.txt](https://github.com/djchopp/scaling-octo-waddle/blob/master/lab_5_ws/src/drive_jackal/CMakeLists.txt)). This file will be placed at the location defined by the ```JACKAL_URDF_EXTRAS``` environment variable. On the jackels for EE5900 this is set in ```/etc/ros/setup.bash``` and is set to ```/home/rsestudent/SICK.urdf```; this environment variable __MUST__ be defined prior to building the package for the code to work properly.

### Launch Files:
[drive_jackal.launch](https://github.com/djchopp/scaling-octo-waddle/blob/master/lab_5_ws/src/drive_jackal/launch/drive_jackal.launch) will start all the required nodes for headless operation. In this case, the required nodes are: sicklms (to publish lidar data from the [LMS291](http://sicktoolbox.sourceforge.net/docs/sick-lms-technical-description.pdf)), auto_drive (to pseudo-randomly drive the robot around), and rosbag (to record data for post-processing).

[filter_replay_jackal.launch](https://github.com/djchopp/scaling-octo-waddle/blob/master/lab_5_ws/src/drive_jackal/launch/filter_replay_jackal.launch) will start all the required nodes for rosbag replay and map generation operation. In this case, the required nodes are: gmapping (to create a map from tf and scan data), and auto_replay (to start/end play of the rosbag, and save the map file). The gmapping parameters were intially based off of [lab_three_rviz.launch](https://github.com/jtradwil/barnyard_birthday/blob/master/lab_three_ws/src/jackal_map/launch/lab_three_rviz.launch) from the [barnyard_birthday](https://github.com/jtradwil/barnyard_birthday) group.

[test_lms.launch](https://github.com/djchopp/scaling-octo-waddle/blob/master/lab_5_ws/src/drive_jackal/launch/test_lms.launch) will start just the sicktoolbox_wrapper with the proper parameters. This can be used when wishing to view laser data in rviz.

### Scripts:
[auto_drive.py](https://github.com/djchopp/scaling-octo-waddle/blob/master/lab_5_ws/src/drive_jackal/scripts/auto_drive.py) is a script used to pseudo-randomly navigate the robot around and avoid obstacles. The thought is that given the semi-random nature of the driving, a fairly complete map will be able to be generated from the lidar data. This code is heavily based off of [rand_move.py](https://github.com/jtradwil/barnyard_birthday/blob/master/lab_three_ws/src/jackal_map/scripts/rand_move.py) from the [barnyard_birthday](https://github.com/jtradwil/barnyard_birthday) group.

[auto_replay.py](https://github.com/djchopp/scaling-octo-waddle/blob/master/lab_5_ws/src/drive_jackal/scripts/auto_replay.py) is a script used to start playback of the rosbag, and save the map file. This code is partially based off of [rand_move.py](https://github.com/jtradwil/barnyard_birthday/blob/master/lab_three_ws/src/jackal_map/scripts/rand_move.py) from the [barnyard_birthday](https://github.com/jtradwil/barnyard_birthday) group.