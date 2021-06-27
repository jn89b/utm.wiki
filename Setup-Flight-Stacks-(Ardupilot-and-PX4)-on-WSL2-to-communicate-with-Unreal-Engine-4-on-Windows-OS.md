## IP Port connections for connection between Simulator and JASON FILE
Start Up Ubuntu 20.04 and in the terminal enter the following command


On Windows side open up Windows PowerShell and enter the following command
```
ipconfig
```

## PX4 
```
cd /home_directory    #go to your home directory 
git clone https://docs.px4.io/master/en/dev_setup/building_px4.html    #download the PX4 repo
cd /PX4-Autopilot     #go to the PX4 directory 
make px4_sitl_default none_iris    #make the PX4 sitl without the model
```
It must be noted that you might need to install additional Python packages, just check what the terminal says and follow what they say.

Afterwards open up another terminal and do the following command

## Ardupilot


## Airsim ROS
Open another terminal 
```
cd Airsim/ros 
source devel/setup.bash
roslaunch airsim_ros_pkgs airsim_node.launch output:=screen host:=$WSL_HOST_IP    #connects with the WSL HOST IP address
```
