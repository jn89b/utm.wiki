## IP Port connections for connection between Simulator and JASON FILE
Start Up Ubuntu 20.04 and in the terminal enter the following command

On Windows side open up Windows PowerShell and enter the following command:
```
ipconfig
```
The area underlined in red is the **WSL2_ip**

![Windows Powershell WSL2_ip](https://github.com/jn89b/utm/blob/master/images/powershell_ip.PNG)

On Ubuntu side enter the following command: 
```
ip address
```
The area underlined in red is the **ubuntu_ip**

![](https://github.com/jn89b/utm/blob/master/images/linux_ip.PNG)

These two address are important for the setup of Airsim communication with WSL2 for the sake of this tutorial we will keep notate the ipconfig address as the **WSL2_ip** and for the Ubuntu side, we will notate this as **ubuntu_ip**.

## PX4 
```
cd /home_directory    #go to your home directory 
git clone https://docs.px4.io/master/en/dev_setup/building_px4.html    #download the PX4 repo
cd /PX4-Autopilot     #go to the PX4 directory 
make px4_sitl_default none_iris    #make the PX4 sitl without the model
```
It must be noted that you might need to install additional Python packages, just check what the terminal says and follow what they say.

## Ardupilot
Follow procedure to build Ardupilot:
https://ardupilot.org/dev/docs/building-setup-linux.html

After that in the Ubuntu terminal run ip address show 
![](https://github.com/jn89b/utm/blob/master/images/image.png) 
For the underlined red line in your jason file copy that address and paste it into your "UDPIP" address of your jason file for AirSim this will allow Airsim to connect to Ardupilot, which is ran in the Ubuntu Virtual Machine

## Airsim ROS
Need to launch PX4 with make sitl px4 none before running ROS to get the connections to work
Open another terminal 
```
cd Airsim/ros 
source devel/setup.bash
roslaunch airsim_ros_pkgs airsim_node.launch output:=screen host:=$WSL_HOST_IP    #connects with the WSL HOST IP address
```
