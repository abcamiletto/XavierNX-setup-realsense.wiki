
Move the robot in position, over the white line it has to follow.
Open a Terminator Terminal and do the following:

## Overall check

1. **Launch the setup launch file**

> 	  roslaunch mastermind 0_main.launch

2. **Launch the Visual Odometry**

>     roslaunch mastermind 5_only_VO.launch

This launch file only inits the Visual Odometry part of the fourth launch file (not the SLAM algorithm)
3. **Check if everything it's working**

Look at the following topics:

 - /camera1/imu
 - /camera2/imu
 - /robot_odom_wheels
 - /rtabmap/odom

If everything seems ok, kill ROS and redo steps 1 and 2

## Recording

4. **Actually record the topics**

> rosbag record -O inputs.bag -tcpnodelay /camera1/imu /camera2/imu /robot_odom_wheels /rtabmap/odom

If i'm not mistaking it will save the file wherever you run this command
5. **Make the robot follow the trajectory**
At least 5-6 times