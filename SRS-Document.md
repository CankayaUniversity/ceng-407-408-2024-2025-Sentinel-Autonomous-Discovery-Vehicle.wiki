
***
# 1. Introduction

## 1.1. Purpose of This Document

<div align="justify"> The purpose of this document is to provide a detailed understanding of the scope, capabilities, functions and hardware of Sentinel. It plays an important role as it is a reference for the development team, stakeholders and other organizations involved in the development and improvement of Sentinel. This document covers the entire development lifecycle of Sentinel from concept to development. It provides a detailed description of the objectives, user interactions, vehicle motion, environment mapping and system architecture for the successful physical implementation and development of this vehicle. </div>

## 1.2. Scope of The Project

<div align="justify"> The Sentinel idea stemmed from the development of unmanned vehicle technologies in modern warfare. In today’s world, many countries use technology in the defense industry for both self-defense and operational purposes. When these vehicles are not used, they cause many soldiers to lose their lives. For this reason, there is a great need for unmanned vehicles in war zones. For this reason, many countries are investing in these vehicles. This situation caught our interest and we decided to make an autonomous environment mapping vehicle. However, our vehicle is a proof of concept and isn’t suitable for the war zone.

The main purpose of Sentinel is to create 2D and 3D maps of its surroundings by moving autonomously. The vehicle can be sent to dangerous places to autonomously map the environment, thus preventing personnel loss. It can be used to create a map of the environment in many areas such as buildings that are not safe to enter, war zones and places contaminated with harmful gases. The importance of this is that it gives an idea about the place without human interaction and provides detailed 3D environment mapping that shows dangers in advance. It can also be used to detect life in rescue operations when a thermal camera is used.

The vehicle is mainly equipped with Raspberry Pi5, which runs on Ubuntu, YDLidar X2, and Picamera 3. The data collected from the lidar sensor and camera are combined and used to generate the 3D map utilizing the rtabmap_ros,  a package used to generate a 3D point of clouds of the environment and/or to create a 2D occupancy grid map for navigation. It will mainly use the Robot Operating System (ROS) to control both autonomous and manual movement, and environment mapping. 
The collected data is planned to be processed at a remote computer that is also equipped with ROS, and only the movement command from the remote computer will be returned to Sentinel. In this way, we also plan to provide a manual control mechanism which allows our users to interact with the vehicle any given time. Moreover, the generated map and the camera footage will be available to the user at the remote computer in real-time.

After the map has been generated, we plan to assign jobs to the Sentinel, such as finding the red chair from the generated map, and it will find that red chair. To achieve this, we also plan to detect the objects using YOLO, a library for object detection, and then store these informations using rosbag. 

In summary, users can control the movement of the vehicle, view images from the vehicle, and view 2D and 3D maps in real time. All of this is done on a remote computer. On the other hand, Sentinel is responsible for sending sensor and camera data to the remote computer and obeying the command received from the remote computer. In the following sections of this SRS report, these functionalities and the hardware used for the vehicle will be explained in detail.
</div>

## 1.3. Glossary

| Term                  | Description                                                                                                                                 |
|-----------------------|---------------------------------------------------------------------------------------------------------------------------------------------|
| Bags                  | A bag is a file format in ROS for storing ROS message data.                                                                                |
| C++                   | Programming Language                                                                                                                       |
| DC Motor              | A DC motor is an electrical motor that uses direct current (DC) to produce mechanical force. The most common types rely on magnetic forces produced by currents in the coils. |
| DSI                   | The Display Serial Interface (DSI) is a specification by the Mobile Industry Processor Interface (MIPI) Alliance aimed at reducing the cost of display controllers in a mobile device. |
| FPC                   | FPC connectors have been established in response to challenges in this emerging industry which calls for smaller centerline or timer distances, smaller capacity heights, and lightweight interconnection solutions as the industry trends towards miniaturization. |
| HDR                   | High dynamic range (HDR), also known as wide dynamic range, extended dynamic range, or expanded dynamic range, is a signal with a higher dynamic range than usual. |
| L298N                 | Motor driver that helps you control the motors.                                                                                           |
| L298N Motor Driver    | The L298N motor driver is a versatile module used to control both the speed and direction of DC motors.                                    |
| Li-ion Battery        | Li-ion battery is a type of rechargeable battery that uses the reversible intercalation of Li+ ions into electronically conducting solids to store energy. |
| LiDAR                 | LiDAR is short for Light Detection and Ranging. In LiDAR, laser light is sent from a source (emitter) and reflected off objects in the scene. |
| NVMe                  | NVM Express (NVMe) is an open, logical-device interface specification for accessing a computer's non-volatile storage media usually attached via the PCI Express bus. |
| Pi Camera Module 3    | Compact camera from Raspberry Pi.                                                                                                          |
| Power Bank            | A power bank or battery bank is a portable device that stores energy in its battery. Power banks are made in various sizes and typically based on lithium-ion batteries. |
| Publisher/Subscriber  | Publish/subscribe is a messaging pattern where publishers categorize messages into classes that are received by subscribers.               |
| Python                | Programming Language                                                                                                                       |
| RAM                   | Random-access memory (RAM) is a form of electronic computer memory that can be read and changed in any order, typically used to store working data and machine code. |
| Raspberry Pi 5        | Small single-board computer.                                                                                                               |
| ROS                   | Robot Operating System (ROS or ros) is an open-source robotics middleware suite that helps you build robot applications.                   |
| ROS Topic             | Buses over which nodes exchange messages.                                                                                                  |
| Rosbag                | A set of tools for recording and playing back to ROS topics.                                                                               |
| RPM                   | RPM stands for revolutions per minute and is a measure of how fast the engine is spinning.                                                |
| RTAB-Map              | ROS framework for 3D and 2D mapping.                                                                                                       |
| SD Card               | Secure Digital, officially abbreviated as SD, is a proprietary, non-volatile, flash memory card format that the SD Association (SDA) developed for use in portable devices. |
| SLAM                  | Simultaneous Localization and Mapping. Algorithm for mapping. Build a map and localize your vehicle in that map at the same time.          |
| SSD                   | A solid-state drive (SSD) is a type of solid-state storage device that uses integrated circuits to store data persistently.                 |
| The Sentinel          | The sentinel is a Discovery Vehicle. The name of our project, The Sentinel, is an autonomous vehicle with features such as 3D mapping and object detection. |
| Ubuntu                | Linux-based operating system.                                                                                                              |
| YDLidar X2            | 360-degree two-dimensional rangefinder sensor.                                                                                            |
| YOLO                  | You Look Only Once. Open source library that helps you object detection.                                                                  |


# 2. Overall Description

## 2.1. User Characteristics

### 2.1.1. Operators
<div align="justify">The Operator is responsible for monitoring and controlling The Sentinel's operations. Their tasks include both manual and autonomous movement. Operators can use tools such as a keyboard or joystick for manual control, or manage its autonomous functions through a user interface. This type of user must have a basic understanding of The Sentinel's functionalities, as well as the minimum technical expertise required for routine tasks.</div>

### 2.1.2. Developers and Engineers
<div align="justify">The developers and engineers are responsible for designing, implementing, and maintaining both the hardware and software systems of The Sentinel. This also includes working with advanced technologies like ROS (Robot Operating System), mapping and path planning algorithms, and data processing frameworks. The developers and engineers should be capable of performing troubleshooting, optimizing the system, and making sure it works reliably in a variety of conditions. Moreover, they might be required in deploying updates, enhancing performance, or resolving various kinds of technical challenges that may occur while the system is operational.</div>


## 2.2 Product Perspective

<div align="justify"> The Sentinel includes different hardware and software systems. The Sentinel Project aimed to produce a vehicle prototype with the specified features. So we used hardware tools for the prototype. On the software part Sentinel includes different computer science concepts: mapping algorithms (SLAM), path planning algorithms, object detection algorithms and also communication protocols. These algorithms will be implemented by different programming languages: C++, Python. Additionally we use ROS2 and its frameworks like RTAB-Mapfor implementing these features. On the hardware part since our project is a vehicle, we used 4 wheels and 4 motors. The 2 motors on the right and the 2 motors on the left are connected in series with each other. Motors are powered by 8 x AA batteries with the voltage of 12V.  The L298N motor driver is used to controlling motors for forward, backward left and right movement. The brain for the vehicle is Raspberry Pi 5. Raspberry Pi 5 is responsible for gathering visual data from Pi Camera Module 3 and distance data from YDLidar X2 which both are mounted on Raspberry Pi. When this data gathering Raspberry Pi real time streams both visual and distance data to a remote computer from ROS2 publisher/subscriber protocol. Remote computers are responsible for computations like mapping, object detection and path planning. For autonomous driving, a remote computer sends movement commands from the output of computations  to Raspberry Pi and at Raspberry Pi this command is executed according to the input received.  The detailed explanation of the hardware interface will be given at 3.1.2. Hardware Interfaces section and software interface will be given at 3.1.1.

&nbsp;

In the below table, we stated what are the features of our vehicle, summarized explanation, and which tools we will use as hardware.

&nbsp;

| **Task**                 | **Definition**                                                                                  | **Hardware Tools**                                                                                   |
|:----------------------:|:-----------------------------------------------------------------------------------------------:|:--------------------------------------------------------------------------------------------------:|
| Manual Driving       | The Sentinel shall operate by a user from <br>a remote computer with a joystick or keyboard.      | - Raspberry Pi 5 <br> - Remote Computer <br> - Joystick or Keyboard <br> - 4 x motor <br> - Vehicle Chassis & tires <br> - L298N Motor Driver |
| Autonomous Driving   | The Sentinel shall operate by itself <br>while considering the ROS2 outputs.                      | - Raspberry Pi 5 <br> - Remote Computer <br> - YDLidar X2 <br> - 4 x motor <br> - Vehicle Chassis & tires <br> - L298N Motor Driver |
| 3D Mapping           | The Sentinel shall autonomously map unknown<br> environments using ROS2's framework RTAB-Map.     | - Raspberry Pi 5 <br> - Remote Computer <br> - YDLidar X2 <br> - Pi Camera Module 3             |
| Object Detection     | The Sentinel shall classify the <br>objects at unknown environments.                              | - Raspberry Pi 5 <br> - Remote Computer <br> - Pi Camera Module 3                               |
| Real Time Data Stream| The Sentinel shall stream gathered camera and<br> lidar data to remote computer and web applications. | - Raspberry Pi 5 <br> - YDLidar X2 <br> - Pi Camera Module 3                                    |

## 2.3 Product Functions

**Manuel Movement:** <div align="justify"> The system is designed to performs directional movements based on user i̇nputs (left, right, up, down) either from joystick or a keyboard from joystick or keyboard.

&nbsp;

**Autonomous Movement:** <div align="justify"> The system is designed to perform movement according to the system output from ROS2. The ROS2 output includes direction and speed. The system can handle the speed with the motor rpm rated from 0-100, adjusting the motor rpm according to the incoming speed value and providing the speed correctly.

&nbsp;

**Data Collection:** <div align="justify"> The system is equipped to collect visual data in the form of images and videos using the Pi Camera Module 3, which is integrated to Raspberry Pi 5  hardware. Additionally it can gather comprehensive 360-degree distance measurement using the YDLidar X2 sensor, which operates with ROS2.
 
&nbsp;

**Real Time Data Transfer:** <div align="justify"> The system enables real-time transfer of camera and LiDAR data using the ROS2 publisher/subscriber protocol. The data collected on the Raspberry Pi is transmitted to the remote computer efficiently, utilizing ROS2’s message framework.  Both the Raspberry Pi and the remote computer run ROS2 to ensure communication.

&nbsp;

**2D Mapping:** <div align="justify"> The system can create a real-time 2D grid map of an unknown environment using distance and angle data from a LiDAR sensor. It employs the RTAB-Map framework, integrated within ROS2, to generate the 2D grid. RTAB-Map constructs the grid by considering the vehicle’s starting point and the incoming distance measurements. Additionally, it detects loop closures (instances where the vehicle revisits a previously mapped location) and resolves them to prevent mapping errors or confusion.

&nbsp;

**3D Mapping:** <div align="justify"> The system can create a 3D map of the environment using RTAB-Map, similar to how 2D mapping is performed. However, 3D mapping includes additional considerations. During the mapping process, image data from a camera integrated with a LiDAR sensor is placed on the map based on distance and angle. Unlike 2D mapping, which primarily considers distances along the x-axis, 3D mapping also incorporates distances along the y-axis, resulting in a three-dimensional representation of the environment.

&nbsp;

**Object Detection:** <div align="justify"> The system can perform real-time object detection in an unknown environment using a Pi Camera Module 3 mounted on the vehicle. It utilizes a deep learning-based object detection framework YOLO (You Only Look Once), integrated into ROS2 to identify and classify objects in the surroundings. The system processes the camera's video feed to detect objects considering their position and size in the environment.

# **3. Requirement Specification**
 
## **3.1. External Interface Requirements**

### **3.1.1. User Interface**


<div align="justify">	The Sentinel application is used for the web. The Sentinel's user interface should be clear and understandable in English. In this context, as the Discovery Vehicle advances within the area it is exploring in The Sentinel User Interface, the images obtained from the camera and the 2D and 3D maps created with various algorithms will lively be presented to the user. With its simple, sustainable, easy-to-use interface, Sentinel will be able to offer various functions to the user. It offers many features to the users such as being able to go to the marked point on the map, being able to go to the location of the object by visualizing the objects detected with the camera on the map, and being able to view past mappings on user history. Users can create his/her account to access The Sentinel’s features easily. In the interface section, users can prevent the camera image from appearing with the live stream feature, and can only enable the map display feature. They can also experience the mapping features of the Sentinel Discovery Vehicle by choosing between manual mapping and autonomous mapping options. In addition to the live camera image during mapping, distance and proximity data from Lidar are also presented to users in the web interface. It can also be observed how close the discovery vehicle gets to an object. 
</div>

### **3.1.2. Hardware Interface**

<div align="justify">The Sentinel requires many separate components in the hardware section. Many hardware requirements for the use of features such as autonomous movement, object detection, and 2D -  3D Mapping are as in the table below. With these products, The Sentinel Autonomous Discovery Vehicle emerges. The intended uses, product images, and descriptions are also included.</div>
&nbsp;


| **Figure**                                                                                                                                          | **Product Name**                          | **Purpose of Use**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
|------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <img src="https://github.com/user-attachments/assets/8094e866-3181-4e3f-831d-977038d0f227" alt="Raspberry Pi 5" width="500"/>                        | **Raspberry Pi 5**                        | Raspberry Pi is a cheap, small computer that has 8 GB RAM that runs Linux (various distributions), but also provides a series of GPIO (general purpose input/output) pins that allow you to control electronic components for physical computing. The Sentinel uses the Raspberry Pi for remote manual control, communication with the remote computer via ROS (Robot Operating System), and sending the image captured via the PiCamera and Lidar data to the remote computer for processing. |
| <img src="https://github.com/user-attachments/assets/9f17a1a7-8aa2-4f05-8055-3c6cb5e08c69" alt="LIDAR" width="500"/>                                 | **LiDAR**                                 | LiDAR is short for Light Detection and Ranging. In LiDAR, laser light is sent from a source (emitter) and reflected off objects in the scene. LiDAR is an optical technology that is often cited as a key method for range sensing for autonomous vehicles. The Sentinel uses the LiDAR sensor to provide users with features such as autonomous movement, obstacle detection, and 3D Mapping.                                                                                             |
| <img src="https://github.com/user-attachments/assets/0acfb9fd-5c76-4ee7-9dfd-777e757b385e" alt="Pi Camera Module 3" width="500"/>                    | **Pi Camera Module 3**                    | Pi Camera Module 3 is the most popular and latest in the mainstream Raspberry Pi camera class. It has 12 MP and provides good low-light photography and output thanks to its improved low-light intensity. This module also supports High Dynamic Range (HDR), which makes it easier to get a sharp image output. The Sentinel processes the images obtained by the Pi Camera for object detection and displays the detected objects on 3D mapping.                                                    |
| <img src="https://github.com/user-attachments/assets/4249184a-a1d4-4721-becd-e5ec256170f1" alt="Vehicle Chassis Kit" width="500"/>                   | **Vehicle Chassis Kit**                   | The vehicle chassis kit forms the foundation and body of The Sentinel. There are 4 separate 6V parallel-connected motors for 4 wheels. It is 2-story with an extra chassis piece, lidar, and camera on the top. Powerbank, Motor driver, Raspberry Pi 5, breadboard, and cables are also located on the chassis. There are also 2 battery slots for the batteries needed to power the wheels.                                                                                              |
| <img src="https://github.com/user-attachments/assets/a95d2d29-d054-4bbf-b6b2-11378232b768" alt="Motor Driver" width="500"/>                          | **L298N Motor Driver**                    | The L298N motor driver is a versatile module used to control both the speed and direction of DC motors. Used this driver to provide precise motion and control for The Sentinel, powered by the Raspberry Pi 5. The L298N can drive up to four DC motors, making it an ideal choice for our system’s requirements.                                                                                                                                                                                  |
| <img src="https://github.com/user-attachments/assets/200be9b6-fa34-4107-ab61-704184e77ba8" alt="Power Bank" width="500"/>                            | **PowerBank**                             | The Sentinel requires the use of a power bank to power the Raspberry Pi. The power bank, which provides 5V 5A output, provides enough power to power the Raspberry Pi.                                                                                                                                                                                                                                                                                                                                     |
| <img src="https://github.com/user-attachments/assets/85674983-1375-46e0-bb45-74bd115fce02" alt="SSD" width="500"/>                                   | **NVMe 2.0 500 GB SSD**                   | To provide data flow and communication via Robot Operating System (ROS), ROS must also be installed on Raspberry Pi 5. Since SD cards are insufficient in speed and storage, the SSD with NVMe technology, which can transmit data at high speed with 500 GB storage, is used in The Sentinel. SSD is also of great importance for using the GUI of Raspberry Pi.                                                                                                           |
| <img src="https://github.com/user-attachments/assets/64b61af8-c2b6-47ad-bfba-4c01c65c2cd9" alt="Lion Battery" width="500"/>                            | **12V Lithium-ion Battery**               | For the system to work properly, the motors must be given sufficient power. In this way, The Sentinel can move with the energy given to the wheels. For this purpose, sufficient power can be provided with a 12V Lithium-ion Battery. Since it is rechargeable, it contributes to recycling.                                                                                                                                                                                   |
| <img src="https://github.com/user-attachments/assets/44daee89-1408-4987-be1f-22864fb0e1f3" alt="Display Cable" width="500"/>                         | **Raspberry Pi Display Cable**            | With the Raspberry Pi Display Cable, you can physically connect the Pi Camera Module 3 and Raspberry Pi 5 and establish a connection between them. Technically Shielded cable to connect a DSI display to the 22-way FPC connector on Raspberry Pi 5.                                                                                                                                                                                                                                                     |
| <img src="https://github.com/user-attachments/assets/656dde80-318a-4a32-bd4e-f54b0130ff3e" alt="External Cables" width="500"/>                       | **External Wires, Connectors, and Breadboard** | Breadboard, external cables, and connectors are needed for many hardware operations such as connections between Raspberry Pi and motors, opening and closing motor connections, etc.                                                                                                                                                                                                                                                                                                                       |
| <img src="https://github.com/user-attachments/assets/4f87c952-313a-417f-903b-9b1210ecfe44" alt="NVME" width="500"/>                                  | **Raspberry Pi M.2 HAT+**                 | To use Raspberry Pi effectively and speed it up, we need an M.2 NVMe HAT to connect the NVMe SSD we use to Raspberry Pi. External drives can be associated with M.2 HAT, accelerating data transfer.                                                                                                                                                                                                                                                              |




### **3.1.3. Software Interface**

<div align="justify">The Sentinel uses a client-server architecture. The client runs on the Raspberry Pi 5 and uses Ubuntu as the operating system to support the ROS environment. The server runs on a remote computer. This architecture facilitates communication between the Raspberry Pi and the remote computer to control system movement based on camera and sensor data.</div>

#### **3.1.3.1. Sensor and Camera Interface**

<div align="justify">The Raspberry Pi, as the client, is responsible for capturing the required data, such as camera and sensor information. The captured data will be transmitted to the server for processing. As an input, the client will capture data at a constant frequency and stream it to the server. The sensor data will be in a structured format compatible with ROS messages. The camera data will be sent to the server after being compressed to reduce the image size and facilitate faster communication.</div>

#### **3.1.3.2. Movement Control Interface**

<div align="justify">The Sentinel supports both manual and autonomous movement. The movement control system is handled by ROS on the server. Manual movement includes two control systems: keyboard and joystick. In the keyboard system, when certain keys are pressed, the server sends the appropriate movement messages, such as 'Forward.' Similarly, in the joystick system, movement messages are sent, but the joystick also includes a coefficient that specifies how far the system will move. For autonomous movement, the server uses ROS to process the sensor and camera data, plan the best path for movement, and send the appropriate movement message to the client to move.</div>

#### **3.1.3.3. ROS Node Architecture**

<div align="justify">Both server and client will run on separate ROS nodes that interact with each other through publisher/subscriber architecture. </div>
&nbsp;

**Client:**
* **Sensor Nodes:** Collects the necessary sensor and camera data and publishes it to the ROS topic.
* **Movement Nodes:** Receive movement commands (either from manual and autonomous) and send signals to the vehicle’s actuators.

**Server:**
* **Sensor Processing Nodes:** Process the camera and sensor data to detect obstacles, identify the vehicle environment.
* **Path Planning Nodes:** Uses the path planning algorithms to optimize the movement of the vehicle.
* **Control Nodes:** Sends movement instructions to client based on the processed data and planned path.

### **3.1.4. Communication Interface**

<div align="justify">	The remote server and the vehicle are communicating with Wi-Fi technology. They must be on the same network. They will send and receive messages with the ROS publisher-subscriber model. 
</div>
&nbsp;
<div align="justify">
The publisher-subscriber model is a way of communicating in ROS (Robot Operating System) that helps share information between nodes using messages. In this model, a broadcaster allows multiple nodes to exchange data, such as sensor readings, control signals, or other information, by grouping it under a specific topic. For example, one node can send sensor data (publish), which other nodes can receive and use (subscribe).
</div>
&nbsp;
<div align="justify">
A subscriber is like a listener that tunes in to a specific topic. It receives the messages broadcasted on that topic and processes the data to make decisions or control devices. Topics act as communication channels with names where publishers send messages and subscribers receive them.
. </div>
&nbsp;
<div align="justify">
Messages are structured pieces of data containing fields, like numbers or text, based on the application's needs. This model is important because it keeps publishers and subscribers independent. They can work without knowing about each other, which makes the system more flexible and modular. Multiple publishers and subscribers can communicate over the same topic without interfering with each other.
. </div>
&nbsp;

## **3.2. Functional Requirements**

| Use Case Numbers                              | SRS/4.1                                                                                                                                     |
|-----------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------|
| Use Case Name                                 | Get Movement Command                                                                                                                        |
| Related Use Cases                             | Set Movement Command                                                                                                                        |
| Description                                   | Sentinel gets the movement command from Remote Computer System or User at the Remote Computer                                               |
| Inputs                                        | Movement Command                                                                                                                            |
| Source                                        | Remote Computer System                                                                                                                      |
| Precondition                                  | Connection between the Remote Computer System and Sentinel must be stable                                                                   |
| Postcondition                                 | Sentinel gets the movement command from the Remote Computer System                                                                          |
| Scenario                                      | 1- The Remote Computer System or the User at the Remote Computer System sends the movement command<br>2- Sentinel gets the movement command |
| Exceptional Situations &<br>Alternative Flows | Connection between the Remote Computer System and Sentinel might be lost, Sentinel stops until the connection is re-established                                                                                                          |


| Use Case Numbers                              | SRS/4.1                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
|-----------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Use Case Name                                 | Change Movement Mode                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| Related Use Cases                             | Keyboard Movement, Joystick Movement, Set Movement Command                                                                                                                                                                                                                                                                                                                                                                                                                               |
| Description                                   | In order for the Sentinel to move autonomously or manually, its movement mode must be changed.                                                                                                                                                                                                                                                                                                                                                                                           |
| Inputs                                        | Movement Mode                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| Source                                        | Remote Computer System                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| Precondition                                  | Connection between the Remote Computer System and Sentinel must be stable                                                                                                                                                                                                                                                                                                                                                                                                                |
| Postcondition                                 | Remote Computer System changes the Sentinel’s movement mode                                                                                                                                                                                                                                                                                                                                                                                                                              |
| Scenario                                      | 1- The Remote Computer System or the User at the Remote Computer System sends the movement command<br>2- Sentinel gets the movement command                                                                                                                                                                                                                                                                                                                                              |
| Exceptional Situations &<br>Alternative Flows |_Scenario 1:_<br>&nbsp;1- Initially Movement Mode is set to autonomous.<br>&nbsp;2- If user at the Remote Computer wants to move the sentinel manually, user changes the movement mode.<br>&nbsp;3- Sentinel's movement mode has been set to manual.<br>_Scenario 2:_<br>&nbsp;1- Initially Movement Mode is set to manual.<br>&nbsp;2- If user at the Remote Computer wants Sentinel to move autonomously, user changes the movement mode.<br>&nbsp;3- Sentinel's movement mode has been set to manual. |

| Use Case Numbers                      | SRS/4.2, SRS/4.4                             |
|---------------------------------------|----------------------------------------------|
| Use Case Name                         | Collect Camera and Sensor Data               |
| Related Use Cases                     | None                                         |
| Description                           | System collects data from camera and sensors that are mounted on the vehicle. |
| Inputs                                | Camera and Sensor Data.                      |
| Source                                | Camera and Sensor hardware.                  |
| Precondition                          | Camera and sensors must be properly mounted on vehicle hardware. |
| Postcondition                         | The vehicle system acquires camera and sensor data. |
| Scenario                              | 1. Camera and sensors start to work. <br> 2. Vehicle System collects the data. |
| Exceptional Situations & Alternative Flows | If there is a hardware problem between the camera or sensor hardware and the Raspberry Pi, data acquisition stops. In this situation harware problem should be fixed.|

| Use Case Numbers                               | SRS/4.1, SRS/4.2, SRS/4.3, SRS/4.4, SRS/4.5                                                                                                                                          |
|------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Use Case Name                                  | Publish Data to ROS Node                                                                                                                                                             |
| Related Use Cases                              | -                                                                                                                                                                                    |
| Description                                    | System publishes collected camera and sensor data to a ROS Node.                                                                                                                     |
| Inputs                                         | Camera and Sensor Data.                                                                                                                                                              |
| Source                                         | Vehicle System                                                                                                                                                                       |
| Precondition                                   | Camera and sensor data must be acquired.                                                                                                                                             |
| Postcondition                                  | Acquired camera and sensor data publishes to ROS Node                                                                                                                                |
| Scenario                                       | 1. System publishes the data to the ROS node while new data comes.                                                                                                                   |
| Exceptional Situations & Alternative Flows | Connection between the Remote Computer System and Sentinel might be lost, The data transfer stops until the connection is re-established between Remote Computer System and Sentinel. In this situation the connection should be re-established |

| Use Case Numbers                      | SRS/4.1, SRS/4.2, SRS/4.3, SRS/4.4, SRS/4.5 |
|---------------------------------------|---------------------------------------------|
| Use Case Name                         | Get Data From ROS Node                      |
| Related Use Cases                     | -                                       |
| Description                           | The remote computer must get published data from the ROS node. |
| Inputs                                | -                                       |
| Source                                | ROS Publisher Node                          |
| Precondition                          | The camera and sensor data must be published to the ROS node. |
| Postcondition                         | The remote computer acquires camera and sensor data. |
| Scenario                              | 1. The remote computer gets data from the ROS node while new data is being published. |
| Exceptional Situations & Alternative Flows |  The connection between the Remote Computer System and Sentinel might be lost.   The data transfer stops until the connection is re-established between the Remote Computer System and Sentinel. In this situation the connection should be re-established |

| Use Case Numbers                      | SRS/4.2                                      |
|---------------------------------------|----------------------------------------------|
| Use Case Name                         | Stream Data to Web                           |
| Related Use Cases                     | -                                        |
| Description                           | Remote Computer streams data to web applications. |
| Inputs                                | Camera and Sensor Data.                      |
| Source                                | Remote Computer System                       |
| Precondition                          | Camera and sensors are must gathered from ROS node. |
| Postcondition                         | The web application acquires the camera and sensor data. |
| Scenario                              | 1. UDP sockets are opened between remote computers and web applications. <br> 2. Remote computer sends the camera and sensor data through sockets. |
| Exceptional Situations & Alternative Flows | Connection between the Remote Computer System and Sentinel might be lost. The data transfer stops until the connection is re-established between Remote Computer System and Web. In this situation the connection should be re-established |

| Use Case Numbers                      | SRS/4.2                                      |
|---------------------------------------|----------------------------------------------|
| Use Case Name                         | Render Page                                  |
| Related Use Cases                     | -                                         |
| Description                           | Web application renders the page for showing new data. |
| Inputs                                | Latest camera and sensor data.              |
| Source                                | UDP Socket between remote computer and web application. |
| Precondition                          | Camera and sensor data are must be sent from remote computer to web application. |
| Postcondition                         | New data can be seen from the web page.      |
| Scenario                              | 1. Web application acquires data from sockets. <br> 2. Renders the page for showing the last data. |
| Exceptional Situations & Alternative Flows | The web application may stop working, and in this case, the latest data cannot be seen. In this situation web server should be restarted. |


| Use Case Numbers                           | SRS/4.1, SRS/4.3                                                                                                                |
|--------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------|
| Use Case Name                              | Keyboard Movement                                                                                                               |
| Related Use Cases                          | Get Movement Command, Change Movement Mode                                                                                      |
| Description                                | User sends movement data to the server with a keyboard.                                                                         |
| Inputs                                     | Keystroke                                                                                                                       |
| Source                                     | User                                                                                                                            |
| Precondition                               | Server must be on and connected to the working car.                                                                             |
| Postcondition                              | Sentinel will move into the desired direction.                                                                                  |
| Scenario                                   | User will press one of the movement keys on keyboard (w,a,s,d) Server will recognize pressed key                                |
| Exceptional Situations & Alternative Flows | Connection between the Remote Computer System and Sentinel might be lost, Sentinel stops until the connection is re-established |

| Use Case Numbers                           | SRS/4.1, SRS/4.3                                                                                                                |
|--------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------|
| Use Case Name                              | Joystick Movement                                                                                                               |
| Related Use Cases                          | Get Movement Command, Change Movement Mode                                                                                      |
| Description                                | User sends movement data to the server with a joystick.                                                                         |
| Inputs                                     | Joystick Movements                                                                                                              |
| Source                                     | User                                                                                                                            |
| Precondition                               | Server must be on and connected to the working car.                                                                             |
| Postcondition                              | Sentinel will move into the desired direction.                                                                                  |
| Scenario                                   | User will use joystick to move car Server will recognize movement direction and speed                                           |
| Exceptional Situations & Alternative Flows | Connection between the Remote Computer System and Sentinel might be lost, Sentinel stops until the connection is re-established |

| Use Case Numbers                           | SRS/4.1, SRS/4.3                                                                                                                |
|--------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------|
| Use Case Name                              | Set Movement Command                                                                                                            |
| Related Use Cases                          | Get Movement Command, Change Movement Mode                                                                                      |
| Description                                | Sets current movement mode of the Sentinel                                                                                      |
| Inputs                                     | Movement data                                                                                                                   |
| Source                                     | User                                                                                                                            |
| Precondition                               | Server must be on and connected to the working car.                                                                             |
| Postcondition                              | Sentinel will move into the desired direction.                                                                                  |
| Scenario                                   | Server gets movement data from keyboard or joystick Server will send Sentinel related movement command                          |
| Exceptional Situations & Alternative Flows | Connection between the Remote Computer System and Sentinel might be lost, Sentinel stops until the connection is re-established |

| Use Case Numbers                           | SRS/4.3, SRS/4.4                                                                        |
|--------------------------------------------|-----------------------------------------------------------------------------------------|
| Use Case Name                              | Create 2D Map                                                                           |
| Related Use Cases                          | Publish Data to ROS Node,Get Data From ROS Node                                         |
| Description                                | Creates 2D map using sensor data                                                        |
| Inputs                                     | Sensor data                                                                             |
| Source                                     | Sentinel                                                                                |
| Precondition                               | Server must be on and connected to the working car. Sensors must be working.            |
| Postcondition                              | Accurate 2D map must be created.                                                        |
| Scenario                                   | The remote server will process sensor data. Then, the remote server will create the map using the data with built-in library RTAB-Map |
| Exceptional Situations & Alternative Flows | -                                                                                       |

| Use Case Numbers                           | SRS/4.3, SRS/4.4, SRS/4.5                                                                                                                   |
|--------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------|
| Use Case Name                              | Create 3D Map                                                                                                                               |
| Related Use Cases                          | Create 2D Map, Publish Data to ROS Node,Get Data From ROS Node                                                                              |
| Description                                | Creates 3D map using sensor data and camera data.                                                                                           |
| Inputs                                     | Sensor data and camera data                                                                                                                 |
| Source                                     | Sentinel                                                                                                                                    |
| Precondition                               | Server must be on and connected to the working car. Sensors must be working.                                                                |
| Postcondition                              | Accurate 3D map must be created.                                                                                                            |
| Scenario                                   | Server will process sensor data and camera data Server will create the 3D map using the sensor data and camera data together using RTAB-Map |
| Exceptional Situations & Alternative Flows | -                                                                                                                                           |

| Use Case Numbers                           | SRS/4.3                                                                                                                                 |
|--------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------|
| Use Case Name                              | Process Data                                                                                                                            |
| Related Use Cases                          | Get Data From ROS Node                                                                                                                  |
| Description                                | Process the collected sensor and camera data, then synchronize and calibrate the camera data with the sensor data.                      |
| Inputs                                     | Sensor and camera data                                                                                                                  |
| Source                                     | Remote Control System                                                                                                                   |
| Precondition                               | Server, sensors and camera must be available.                                                                                           |
| Postcondition                              | The processed data must be valid for creating 2D and 3D maps, as well as for path planning.                                             |
| Scenario                                   | 1. Get collected data from client<br>2. Synchronize data flow between camera and sensors<br>3. Calibrate camera data with other sensors |
| Exceptional Situations &<br> Alternative Flows |  The incoming data from sensors and camera might be lost during transmission. The system attempts to retransmit the lost data.          |

| Use Case Numbers                           | SRS/4.1, SRS/4.4                                                                                                                            |
|--------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------|
| Use Case Name                              | Path Planning                                                                                                                               |
| Related Use Cases                          | Process Data, Get Data From ROS Node, Set Movement Command                                                                                  |
| Description                                | Plan the path and movement using path planning algorithms based on the collected and calibrated data.                                       |
| Inputs                                     | Calibrated sensor and camera data                                                                                                           |
| Source                                     | Remote Control System                                                                                                                       |
| Precondition                               | Server and sensors must be available. Camera and sensor data must be processed                                                              |
| Postcondition                              | Planned path must be reachable by The Sentinel                                                                                              |
| Scenario                                   | 1. Runs path planning algorithms according to processed data<br>2. Find best paths                                                          |
| Exceptional Situations &<br> Alternative Flows | Generated moves may be invalid, or the planned map might be unreachable. The system recalculates the map and adjusts the moves accordingly. |

| Use Case Numbers                           | SRS/4.5                                                                                                                            |
|--------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------|
| Use Case Name                              | Process the Data for Object Detection                                                                                                                               |
| Related Use Cases                          | Create 3D Map                                                                                  |
| Description                                | Remote Computer System process the data for Object Detection using YOLO library.                                       |
| Inputs                                     | Camera data                                                                                                           |
| Source                                     | Remote Computer System                                                                                                                       |
| Precondition                               | Connection between the Remote Computer System and Sentinel must be stable. Also, 3D Map must be created.                                                              |
| Postcondition                              | Remote Computer System completed the Object detection on 3D Map objects                                                                                              |
| Scenario                                   | 1. The server processes the camera data for object detection using YOLO.<br>2. The Remote Computer System detects the object on the 3D Map.                                                          |
| Exceptional Situations &<br> Alternative Flows | The connection between the Remote Computer System and Sentinel might be lost, and If a 3D Map cannot created, Object detection will not happen.|

| Use Case Numbers                           | SRS/4.5                                                                                                                            |
|--------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------|
| Use Case Name                              | Integrate with 3D Mapping                                                                                                                               |
| Related Use Cases                          | Process the Data for Object Detection, Show the Result                                                                                  |
| Description                                | After the completed Object Detection, detection objects must be integrated with the 3D Mapping to visualize better.                                       |
| Inputs                                     | 3D Mapping, Detection Objects                                                                                                           |
| Source                                     | Remote Computer System                                                                                                                       |
| Precondition                               | Processing the Camera Data for Object detection must be completed.                                                              |
| Postcondition                              | The Remote Computer System completed the integrating of 3D Mapping and Detection of Objects.                                                                                              |
| Scenario                                   | 1. The server processes the 3D Mapping and detection objects together.<br>2. The Remote Computer System integrated 3D Map and Detection object results.                                                           |
| Exceptional Situations &<br> Alternative Flows | Object detection might not be completed. If the server processes the camera data to detect the objects, this use case must wait.|

| Use Case Numbers                           | SRS/4.5                                                                                                                            |
|--------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------|
| Use Case Name                              | Show the Result                                                                                                                              |
| Related Use Cases                          | Integrate with 3D Mapping                                                                                  |
| Description                                | After the completed the integration of 3D Mapping with object detection, the final result is shown to the user.                                       |
| Inputs                                     | 3D Mapping with object detection                                                                                                          |
| Source                                     | Remote Computer System                                                                                                                       |
| Precondition                               | Integration of 3D Mapping with object detection must be completed.                                                              |
| Postcondition                              | The Remote Computer System shows the results for the user at the remote computer.                                                                                              |
| Scenario                                   | 1. The server completes the integration between 3D mapping and detection objects.<br>2. After the completion, show the results to the user.                                                          |
| Exceptional Situations &<br> Alternative Flows | The server cannot complete the integration because of the lack of detection objects or 3D mapping creating errors.|

| Use Case Numbers                           | SRS/4.5                                                                                                                            |
|--------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------|
| Use Case Name                              | Choose the 3D Map with Object Detection mode                                                                                                                               |
| Related Use Cases                          | -                                                                                  |
| Description                                | Users at the Remote Computer System, choose the 3D Map with object detection mode to see the Map with the detection objects in the area.                                        |
| Inputs                                     | User action.                                                                                                           |
| Source                                     | User at the Remote Computer System                                                                                                                       |
| Precondition                               | The user should connect to the server to see the mode options.|
| Postcondition                              | Users can see the 3D mapping with object detection.                                                                                              |
| Scenario                                   | 1. The user start the using system at the remote computer.<br>2. Users choose the 3D Mapping with object detection mode.<br>3. Users can see the 3D Mapping with detection objects.                                                          |
| Exceptional Situations &<br> Alternative Flows | The server might not have completed integration between 3D Mapping and detection objects. Therefore user cannot see the results.|

## **3.3. Non-Functional Requirements**

### **3.3.1. Performance Requirements**

| Performance Requirements |                                                                                     Description                                                                                     |
|:------------------------:|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
|       Response Time      | While real-time video is displayed and path planning algorithms are running, response time must be lower than 1 second. The system must work nearly real-time.                      |
|      Error Handling      | If an unknown error occurs, the system should restart itself, or the car must be returned to the starting location.                                                                 |
|         Workload         | The system must handle multiple sub-systems that are running same time. Path planning, video streaming, 2D and 3D mapping, and object classification will be done at the same time. |
|        Scalability       | Our vehicle will be controlled by a remote computer. Only one server can work on a vehicle at the same time. System shouldn’t crash for any scalability issues.                     |
| Application Requirements | The remote server should have 1 GB ram available and a 4 GB graphics card to process images. The remote server CPU must be able to perform multi-processing.                        |

### **3.3.2. Safety Requirements**

|    Safety Requirements   |                                                                          Description                                                                         |
|:------------------------:|:------------------------------------------------------------------------------------------------------------------------------------------------------------:|
|     Damage Preventing    | The vehicle must make quick and effective maneuvers to avoid obstacles and harmful objects to avoid getting or doing damage.                                 |
|      Error Reporting     | Every system report must be reported in under 2 seconds. Every crucial report must be reported in under 1 second.                                            |
|     Switchable Modes     | The system must allow its user to switch modes between autonomous and manual driving, so that the user can take over the errors.                             |
|    Obstacle Detection    | The system must detect obstacles with high accuracy.                                                                                                         |


### **3.3.3. Security Requirements**

| Security Requirements |                                                  Description                                                  |
|:---------------------:|:-------------------------------------------------------------------------------------------------------------:|
|      Wifi Access      | The connected wifi must be encrypted with a secure password and the mustword must be hidden from the public.  |
| Server Setting & Keys | The server settings and access keys must be protected.                                                        |

### **3.3.4. Software Quality Attributes**

| Software Quality Attributes |                                                          Description                                                         |
|:---------------------------:|:----------------------------------------------------------------------------------------------------------------------------:|
|         Reliability         | The system shouldn’t produce errors in normal conditions and complete the task successfully.                                 |
|          Robustness         | Under heavy environmental conditions the vehicle must be able to complete its tasks.                                         |
|         Portability         | The system should work on Ubuntu and the server should work on Windows.                                                      |
|         Correctness         | Accuracy of predicting obstacles, classifying objects and created map must be over 85%.                                      |
|         Learnability        | The usage of the system should be easy to understand for a strange user. Users must understand the concept in under 2 hours. |
|       Maintainability       | After critical error occurs, the system must restart itself without any loss of information.                                 |
|         Testability         | The system must be tested on the different areas and different environmental conditions.                                     |
|          Efficiency         | The system should use it resources effectively.                                                                              |
|          Usability          | The vehicle should be controlled by a joystick or keyboard from a remote server.                                             |
|           Autonomy          | The car must complete its tasks without human interruption.                                                                  |
|        Modifiability        | The system may be updated, or new features will be added in the future. The system design must allow these changes.          |

# 4. Use Cases

## 4.1. Movement
![Use Case Diagram - Page 1](https://github.com/user-attachments/assets/a465ddc5-1610-43e0-a7a7-2261356865b2)

## 4.2. Data Stream
![Blank diagram - Page 1 (2)](https://github.com/user-attachments/assets/fcd77620-5bf1-4d25-b703-d60c3680c921)

## 4.3. Manual Mapping
![Blank diagram (5)](https://github.com/user-attachments/assets/49cd9843-738e-41ea-b607-087e08c5d8b9)

## 4.4. Autonomous Mapping
![Autonomous Mapping](https://github.com/user-attachments/assets/6fced34d-d828-49f0-9983-de3f74e8b5bb)

## 4.5. Object Detection
![Object Detection Use Case](https://github.com/user-attachments/assets/3d45d9fb-2ba2-4bd7-8ddd-1b18b105e200)

***

# References
[1] M. Labbe, “rtabmap_ros,” 10 December 2023. [Online]. Available:
http://wiki.ros.org/rtabmap_ros. [Accessed 1 December 2024]. <br/>
[2] “YOLO: Real-Time Object Detection,” [Online]. Available: https://pjreddie.com/darknet/yolo/.
[Accessed 1 December 2024]. <br/>
[3] “rosbag,” [Online]. Available: https://wiki.ros.org/rosbag. [Accessed 1 December 2024]. <br/>
[4] A. Anwar, “Create Your First ROS Publisher and Subscriber Nodes,” Medium, 11 February <br/>
2021. [Online]. Available: https://medium.com/swlh/part-3-create-your-first-ros-publisher-andsubscriber-nodes-2e833dea7598. [Accessed 3 December 2024].
