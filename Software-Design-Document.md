***
# Introduction

## 1.1. Purpose of this Document
<div align="justify">
The purpose of this document is to provide a detailed presentation of the structure and architecture of the software included in Sentinel. The document aims to be reference material for developers, stakeholders, and team members by making the design decisions and implementation techniques in the operation of the system clearer. The document mainly includes sequence diagrams, activity diagrams, data flow diagrams (DFD), and user interface designs that help users and team members to get a better understanding of the system’s functions, workflows, and interactions. This approach not only aims to facilitate effective project management through clear communication among team members, but also plays an important role in being a guide for future changes or iterations.
</div>

## 1.2. Scope of this Document

<div align="justify">
The Sentinel idea stemmed from the development of unmanned vehicle technologies in modern warfare. In today’s world, many countries use technology in the defense industry for both self-defense and operational purposes. When these vehicles are not used, they cause many soldiers to lose their lives. For this reason, there is a great need for unmanned vehicles in war zones. For this reason, many countries are investing in these vehicles. This situation caught our interest and we decided to make an autonomous environment mapping vehicle. However, our vehicle is a proof of concept and isn’t suitable for the war zone. The main purpose of Sentinel is to create 2D and 3D maps of its surroundings by moving autonomously. The vehicle can be sent to dangerous places to autonomously map the environment, thus preventing personnel loss. It can be used to create a map of the environment in many areas such as buildings that are not safe to enter, war zones and places contaminated with harmful gases. The importance of this is that it gives an idea about the place without human interaction and provides detailed 3D environment mapping that shows dangers in advance. It can also be used to detect life in rescue operations when a thermal camera is used. The vehicle is mainly equipped with Raspberry Pi5, which runs on Ubuntu, YDLidar X2, and Picamera 3. The data collected from the lidar sensor and camera are combined and used to generate the 3D map utilizing the rtabmap_ros, a package used to generate a 3D point of clouds of the environment and/or to create a 2D occupancy grid map for navigation. It will mainly use the Robot Operating System (ROS) to control both autonomous and manual movement, and environment mapping. The collected data is planned to be processed at a remote computer that is also equipped with ROS, and only the movement command from the remote computer will be returned to Sentinel. In this way, we also plan to provide a manual control mechanism which allows our users to interact with the vehicle any given time. Moreover, the generated map and the camera footage will be available to the user at the remote computer in real-time. After the map has been generated, we plan to assign jobs to the Sentinel, such as finding the red chair from the generated map, and it will find that red chair. To achieve this, we also plan to detect the objects using YOLO, a library for object detection, and then store these information using rosbag. In summary, users can control the movement of the vehicle, view images from the vehicle, and view 2D and 3D maps in real time. All of this is done on a remote computer. On the other hand, Sentinel is responsible for sending sensor and camera data to the remote computer and obeying the command received from the remote computer. In the following sections of this SDD document, sequence diagrams, activity diagrams, and user interfaces of DFD (Data Flow Diagrams) will be shown to provide the development team with a better understanding and impression of the system functions and interfaces, and also to facilitate future improvements.
</div>

## 1.3. Glossary
| Term                     | Description                                                                                       |
|--------------------------|---------------------------------------------------------------------------------------------------|
| Pi Camera Module 3       | Compact camera from Raspberry Pi                                                                 |
| Raspberry Pi 5           | Small single-board computer                                                                      |
| ROS Publisher/Subscriber | Publish/subscribe is a messaging pattern where publishers categorize messages into classes that are received by subscribers. |
| Rosbag                   | A set of tools for recording and playing back to ROS topics.                                     |
| RTAB-Map                 | ROS framework for 3D mapping.                                                             |
| The Sentinel             | The sentinel is a Discovery Vehicle. The name of our project, The Sentinel, is an autonomous vehicle with features such as 3D mapping and object detection. |
| Ubuntu                   | Linux-based operating system                                                                     |
| YDLidar X2               | 360-degree two-dimensional rangefinder sensor.                                                   |
| YOLO                     | You Look Only Once. Open source library that helps you object detection.                         |


# 2.  Overview of Document

<div align="justify">
This report provides an explanation of how the system's designed and functions, and user interfaces. At the beginning, the Architectural Design is discussed to illustrate how the different parts of the system work together. Then, The Data Flow Diagram section presents how information moves within the system starting from the Context Diagram and progressing to more detailed level 1 DFD illustrations, like information movement, data exchange procedures manual and autonomous mapping and object recognition. Class Diagram shows how the system will be implemented and which inheritions will be used. The Activity Diagrams illustrate workflows for tasks to be followed step by step. Sequence Diagram representations give examples for the order of interactions between various system components; ultimately the document encompasses User Interfaces prototypes that help users to understand how layout works. Also, some interaction examples are given in this section.
</div>

# 3. System Design

## 3.1. Architectural Design
![architectural_design](https://github.com/user-attachments/assets/907be775-d75f-4d0f-901a-f9ffc276940e)

## 3.2. Data Flow Diagrams

### 3.2.1. Context Diagram
![lvl0](https://github.com/user-attachments/assets/e7d65cf3-996c-4cca-b0e6-9eb1dadd3a6f)
### 3.2.2. Level 1 DFDs

#### 3.2.2.1. Movement
![Movement-dfd](https://github.com/user-attachments/assets/ba476027-704d-46cc-ad26-65be6520a711)
#### 3.2.2.2 Data Stream
![DataStream-dfd](https://github.com/user-attachments/assets/f912442f-f051-45b1-bd4f-4a031d2a1d9c)
#### 3.2.2.3 Manual Mapping
![lvl1](https://github.com/user-attachments/assets/be88f43d-e030-42ba-93dd-51785b793794)
#### 3.2.2.4. Autonomous Mapping
![dfd_diagram](https://github.com/user-attachments/assets/0d66046d-cabc-48a1-8da3-4d2465b05dac)
#### 3.2.2.5. Object Detection
![Blank diagram (6)](https://github.com/user-attachments/assets/0bbfd94e-fab4-40a9-be73-3d115b8b9c9a)

## 3.3. Class Diagrams

### 3.3.1. Class Diagram for Remote Computer
![class diagram computer](https://github.com/user-attachments/assets/5a4a4639-cc7c-4c44-b2d7-44e27c52855b)

### 3.3.2. Class Diagram for Vehicle (Raspberry Pi)
![class diagram vehicle](https://github.com/user-attachments/assets/870d8bb5-8326-498e-a951-eb07e0360554)

## 3.4. Activity Diagrams

### 3.4.1. Movement
![Movement-activity](https://github.com/user-attachments/assets/868b2e43-b309-4b80-b128-1790ab9cf1bd)

### 3.4.2. Data Stream
![DataStream-activity](https://github.com/user-attachments/assets/0e6ca1a1-6d25-4421-ba95-916232a681e6)

### 3.4.3. Manual Mapping
![act](https://github.com/user-attachments/assets/0f210aaa-9420-4a93-8f9e-ebd1b49acb53)

### 3.4.4. Autonomous Mapping
![activity_diagram](https://github.com/user-attachments/assets/9c248f19-3280-47fd-9c68-d8303c62d19a)

### 3.4.5. Object Detection
![Blank diagram (7)](https://github.com/user-attachments/assets/135ff118-4cd3-49f1-bfb8-7c60a68ec7c2)

## 3.5 Sequence Diagrams

### 3.5.1 Movement
![Movement-seq](https://github.com/user-attachments/assets/c560bdb9-8247-4545-b469-b381dae7c649)

### 3.5.2 Data Stream
![DataStream-sequence](https://github.com/user-attachments/assets/6c5bf007-fd51-4b1d-8f11-a317f063767c)
### 3.5.3 Manual Mapping
![seq](https://github.com/user-attachments/assets/77ecc953-6821-478a-9d1a-caa68deca624)
### 3.5.4 Autonomous Mapping
![sequence_diagram](https://github.com/user-attachments/assets/707b842f-053c-4699-9b60-eb989a2ffaab)
### 3.5.5 Object Detection
![Blank diagram (9)](https://github.com/user-attachments/assets/736d65b1-1a43-4e1a-ab7e-f819aa644612)

## 4. User Interfaces

### 4.1. Home Page 

![Frame 5](https://github.com/user-attachments/assets/aed6e7cc-e082-4943-bb4c-f417663823b8)

### 4.2. Admin Dashboard with 2D Map

![Frame 4](https://github.com/user-attachments/assets/6caab534-ff39-47c5-8fe2-2d4d38d38703)

### 4.3. Admin Dashboard with 3D Map

![Frame 7](https://github.com/user-attachments/assets/bab4629e-abea-413f-82b9-d97fd8dc82b2)

### 4.4. Interactive UI Link
[Interactive User Interface on Figma](https://www.figma.com/proto/XlJogvLIsypZYikcVeXhkN/Sentinel%3A-Autonomous-Discovery-Vehicle?node-id=678-1957&p=f&t=aVYLa2LtVc4KJ8Kf-1&scaling=scale-down&content-scaling=fixed&starting-point-node-id=678%3A1957)

