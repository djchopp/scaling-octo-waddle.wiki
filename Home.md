#Jackal Floor Mapper:

## URDF:
A URDF model has been created that models both the lidar mount, and the LMS291 lidar. Both the lidar mount and LMS291 are modeled as stl's that are oriented to the correct position and given mass/inertial properties via a ```.urdf.xarco file```. The required ```.urdf``` file will be generated as part of the package build process (takes place in  drive_jackal ```CMakeLists.txt```). This file will be placed at the location defined by the ```JACKAL_URDF_EXTRAS``` environment variable. On the jackels for EE5900, this corresponds to ```/home/rsestudent/SICK.urdf``` and __MUST__ be defined for the code to work properly.

## Launch File: