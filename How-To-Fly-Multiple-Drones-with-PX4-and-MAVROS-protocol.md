To control multiple drones in WSL2 Ubuntu terminal first launch 

```
roslaunch utm multiple_drone.launch
```

```
cd PX4-Autopilot
./Tools/sitl_multiple_run.sh 2    # 2 here is the number of vehicles/instances 
```

```
roslaunch utm multiple_drone_tf.launch
```

```
roslaunch utm multiple_drone_mission.launch
```
