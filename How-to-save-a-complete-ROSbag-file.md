
# How to save a complete ROSbag file
Move the robot in position, over the white line it has to follow.
Open a Terminator Terminal and do the following:

## Overall check

1. **Launch the setup launch file**

> 	  roslaunch mastermind 0_main.launch

2. **Launch the Visual Odometry**

>     roslaunch mastermind 5_only_VO.launch

3. **Check if everything it's working**

Look at the following topics:

 - /camera1/imu
 - /camera2/imu
 - /robot_odom_wheels
 - /rtabmap/odom

If everything seems ok, kill ROS and redo steps 1 and 2

4. **Actually record the topics**

> rosbag record -tcpnodelay /camera1/imu /camera2/imu /robot_odom_wheels /rtabmap/odom

5. **Make the robot follow the trajectory**