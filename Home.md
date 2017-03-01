#Jackal Floor Mapper:

## Functional Overview:

### Viewing URDF in Rviz with Laser Data:
To view the jackal with laser model in rviz, you need to set the ros master to the jackal. The jackal needs to be connected to the network. You also need to have the drive_jackal package sourced locally (and also connected to the network). After this, you can run ```roslaunch jackal_viz view_robot.launch``` and then add the scan topic manually



## In Depth Descriptions:

### URDF:
A URDF model has been created that models both the lidar mount, and the LMS291 lidar. Both the lidar mount and LMS291 are modeled as stl's that are oriented to the correct position and given mass/inertial properties via a ```.urdf.xarco file```. The required ```.urdf``` file will be generated as part of the package build process (takes place in  drive_jackal ```CMakeLists.txt```). This file will be placed at the location defined by the ```JACKAL_URDF_EXTRAS``` environment variable. On the jackels for EE5900 this is set in ```/etc/ros/setup.bash``` and is set to ```/home/rsestudent/SICK.urdf```; this environment variable __MUST__ be defined prior to building the package for the code to work properly.

### Launch File:
The launch file ```drive_jackal.launch``` serves to start all the required nodes for headless operation. In this case, the required nodes are: gmapping (for real time mapping), sicklms (to publish lidar data from the LMS291), auto_drive (to pseudo-randomly drive the robot around), and rosbag (to record data for post-processing).

### auto_drive.py:
This script is used to pseudo-randomly navigate the robot around and avoid obstacles. The thought is that given the semi-random nature of the driving, a fairly complete map will be able to be generated from the lidar data.