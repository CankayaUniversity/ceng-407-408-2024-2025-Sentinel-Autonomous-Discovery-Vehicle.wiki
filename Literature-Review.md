# **1. Introduction**

<div align="justify" > Autonomous robotic systems that can map and navigate unknown areas can be advantageous in various fields such as search and rescue, agricultural operations, and industrial automation. The aim of this project is to develop an autonomous vehicle that can perform 3D mapping and autonomous movement using Raspberry Pi, PiCamera, and LIDAR sensor. The two main components used in the development of this project are ROS (Robot Operating System) and SLAM (Simultaneous Localization and Mapping) and these are used for mapping purposes as well as enabling the localization of the vehicle. The role of Raspberry Pi in this case is to act as a publisher that sends the information obtained from the sensors and sends it to a remote computer. PiCamera and LIDAR sensors provide basic visual information and depth information about the environment for mapping and identification of obstacles. <div/>
&nbsp;
<div align="justify" > While the vehicle operates autonomously, its environment is mapped to a 3D model using an application named RTAB-Map. The generated map will be visible in real-time using RViz.  After the generation of the 3D map, we will classify the objects that are found in that environment. This not only makes the environment clearer for the robot, but also provides a clear and active strategy in which autonomous systems can be implemented. The results of the project will provide evidence of the ability of Raspberry Pi, ROS, and SLAM to map an unknown environment in 3D, which can then be used in rescue operations, defense industry, etc. <div/>

# **2. Autonomous Movement**
<div align="justify" > Autonomous vehicles rely on their perception systems to acquire information about their immediate surroundings. It is necessary to detect the presence of other vehicles, pedestrians and other relevant entities. Safety concerns and the need for accurate estimations have led to the introduction of Light Detection and Ranging (LIDAR) systems in complement to camera or radar based perception systems [1]. <div/>

&nbsp;

## **2.1 What is LIDAR**
<div align="justify" >
![figure2](https://github.com/user-attachments/assets/d010348a-957d-45b3-b9c9-e6be3fe939bd)
	The LIDAR (Light detection and ranging) utilizes the laser phenomenon to detect objects. The sensor emits laser pulses (aka light beams) to the surrounding environment, the reflected lights are captured by the sensor. After that, the light speed and time elapsed is used to calculate distance from the object by the LIDAR sensor [2].  </div>
&nbsp;

![lidar](https://github.com/user-attachments/assets/5b075960-2e39-4bec-837e-ea77cd49dbd0)

&nbsp;
_Figure 1: LIDAR Sensor Structure_

## **2.2 Object Detection**
<div align="justify" >The vehicle uses a LIDAR sensor to detect and map nearby obstacles by the LIDAR sensor attached to itself. This allows it to measure distances, creating a real-time 3D map. When an obstacle is detected, the vehicle’s algorithms adjust its route, enabling it to navigate safely and avoid collisions, even in challenging environments. </div>
&nbsp;

## **2.3 Movement & Object Avoidance**

<div align="justify"> The vehicle can move and discover autonomously, but moving and detecting objects is not sufficient for an autonomous vehicle. It also needs to avoid the obstacles which are detected by the LIDAR. There are some algorithms which are used to avoid obstacles while reaching the endpoint. </div>
&nbsp;

### **2.3.1 Bug Algorithm**
 <div align="justify"> The Bug algorithm is a simple obstacle avoidance technique for robots navigating toward a target. When the robot encounters an obstacle, it follows the obstacle's boundary until it finds a point closer to the goal. It then resumes moving directly toward the target. </div>
&nbsp;
&nbsp;

There are different variations, like Bug1 and Bug2:
&nbsp;
* Bug1: The robot circles the obstacle entirely before deciding on the optimal exit point.
&nbsp;

_Figure 2: Bug1 Algorithm_
