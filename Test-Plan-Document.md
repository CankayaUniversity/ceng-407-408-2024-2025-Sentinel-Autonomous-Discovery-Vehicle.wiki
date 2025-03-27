# Test Plan

## 1. Introduction

## 2. Features To Be Tested
### 2.1 Web UI
### 2.2 Hardware
### 2.3 Autonomous Driving
### 2.4 Manual Driving
### 2.5 Manual Mapping
<div align="justify">2D and 3D mapping process while the user drives the Sentinel manually from the joystick.</div>

|   TC_ID  |   Requirements  | Priority |                                           Scenario                                           |
|:--------:|:---------------:|:--------:|:--------------------------------------------------------------------------------------------:|
| MM.2D.01 | Joystick, Lidar | Low      | Sentinel will move with user control  in a straight line without objects in simulation.      |
| MM.2D.02 | Joystick, Lidar | Medium   | Sentinel will move with user control  in different directions without objects in simulation. |
| MM.2D.03 | Joystick, Lidar | Medium   | Sentinel will move with user control  in a straight line with an object in simulation.       |
| MM.2D.04 | Joystick, Lidar | High     | Sentinel will move around with user control with different objects in simulation.            |
| MM.2D.05 | Joystick, Lidar | High     | Sentinel will move around with user control with different objects in the real room.         |

|   TC_ID  |       Requirements      | Priority |                                       Scenario                                       |
|:--------:|:-----------------------:|:--------:|:------------------------------------------------------------------------------------:|
| MM.3D.01 | Joystick, Lidar, Camera | Medium   | Sentinel will move around with user control with different objects in simulation.    |
| MM.3D.02 | Joystick, Lidar, Camera | High     | Sentinel will move around with user control with different objects in the real room. |

### 2.6 Autonomous Mapping

<div align="justify">2D and 3D mapping process while the user drives the Sentinel manually from the joystick.</div>

|   TC_ID  |             Requirements             | Priority |                                  Scenario                                  |
|:--------:|:------------------------------------:|:--------:|:--------------------------------------------------------------------------:|
| AM.2D.01 | Joystick, Lidar, Autonomous Movement | High     | Sentinel will move using an autonomous movement algorithm in a simulation. |
| AM.2D.02 | Joystick, Lidar, Autonomous Movement | High     | Sentinel will move using an autonomous movement algorithm in a real room.  |

|   TC_ID  |                 Requirements                 | Priority |                                  Scenario                                  |
|:--------:|:--------------------------------------------:|:--------:|:--------------------------------------------------------------------------:|
| AM.3D.01 | Joystick, Lidar, Camera, Autonomous Movement | High     | Sentinel will move using an autonomous movement algorithm in a simulation. |
| AM.3D.02 | Joystick, Lidar, Camera, Autonomous Movement | High     | Sentinel will move using an autonomous movement algorithm in a real room.  |

### 2.7 Object Detection
### 2.8 Simulation

## 3. Detailed Test Cases
### 3.1 Web UI
### 3.2 Hardware
### 3.3 Autonomous Driving
### 3.4 Manual Driving
### 3.5 Manual Mapping
|         TC_ID         |                                                       MM.2D.01                                                       |
|:---------------------:|:--------------------------------------------------------------------------------------------------------------------:|
| Purpose               | 2D mapping a single line                                                                                             |
| Requirements          | Joystick, Lidar                                                                                                      |
| Priority              | Low                                                                                                                  |
| Estimated Time Needed | 5-10 seconds                                                                                                         |
| Dependency            | Accurate lidar data                                                                                                  |
| Setup                 | Active Lidar sensor, connect joystick                                                                                |
| Procedure             |  Open simulation world <br>  Clear all the objects <br> Run the movement code <br> Move the Sentinel forward and backward |
| Cleanup               | Close the simulation                                                                                                 |

|         TC_ID         |                                                           MM.2D.02                                                          |
|:---------------------:|:---------------------------------------------------------------------------------------------------------------------------:|
| Purpose               | 2D mapping an empty virtual room                                                                                            |
| Requirements          | Joystick, Lidar                                                                                                             |
| Priority              | Medium                                                                                                                      |
| Estimated Time Needed | 60-120 seconds                                                                                                              |
| Dependency            | Accurate lidar data                                                                                                         |
| Setup                 | Active Lidar sensor, connect joystick                                                                                       |
| Procedure             | Open simulation world<br> Clear all the objects<br> Run the movement code<br> Move the Sentinel in four directions |
| Cleanup               | Close the simulation                                                                                                        |

|         TC_ID         |                                                                                     MM.2D.03                                                                                     |
|:---------------------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| Purpose               | 2D mapping an object over a line                                                                                                                                                 |
| Requirements          | Joystick, Lidar                                                                                                                                                                  |
| Priority              | Medium                                                                                                                                                                           |
| Estimated Time Needed | 5-10 seconds                                                                                                                                                                     |
| Dependency            | Accurate lidar data                                                                                                                                                              |
| Setup                 | Active Lidar sensor, connect joystick                                                                                                                                            |
| Procedure             | Open simulation world<br>Place one object to world<br>Run the movement code<br>Move the Sentinel forward and backward <br>Check the map for an object appearance from Lidar data |
| Cleanup               | Close the simulation                                                                                                                                                            |

|         TC_ID         |                                                                                                 MM.2D.04                                                                                                 |
|:---------------------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| Purpose               | 2D mapping a virtual room with many objects                                                                                                                                                              |
| Requirements          | Joystick, Lidar                                                                                                                                                                                          |
| Priority              | High                                                                                                                                                                                                     |
| Estimated Time Needed | 3 minutes                                                                                                                                                                                                |
| Dependency            | Accurate lidar data                                                                                                                                                                                      |
| Setup                 | Active Lidar sensor, connect joystick                                                                                                                                                                    |
| Procedure             | Open simulation world<br>Place objects to different locations<br>Run the movement code<br>Move the Sentinel to recognize objects and the world<br>Check the created 2D map with respect to created world |
| Cleanup               | Close the simulation                                                                                                                                                                                     |

|         TC_ID         |                                                                                                                      MM.2D.05                                                                                                                     |
|:---------------------:|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| Purpose               | 2D mapping in a real room                                                                                                                                                                                                                         |
| Requirements          | Joystick, Lidar                                                                                                                                                                                                                                   |
| Priority              | High                                                                                                                                                                                                                                              |
| Estimated Time Needed | 4 minutes                                                                                                                                                                                                                                         |
| Dependency            | Accurate lidar data                                                                                                                                                                                                                               |
| Setup                 | Active Lidar sensor, connect joystick, activate motors                                                                                                                                                                                            |
| Procedure             | Connect raspberry pi to power<br>Open motors’ switch<br>Run the movement code from Sentinel<br>Run the movement code from Server <br>Launch Rviz2 and SlamToolBox <br>Move the Sentinel inside the room<br>Check if 2D map matches with real room |
| Cleanup               | Close the Sentinel and other code blocks                                                                                                                                                                                                          |

|         TC_ID         |                                                                                                                                       MM.3D.01                                                                                                                                       |
|:---------------------:|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| Purpose               | Create 3D map of simulated world                                                                                                                                                                                                                                                     |
| Requirements          | Joystick, Lidar, Camera                                                                                                                                                                                                                                                              |
| Priority              | Medium                                                                                                                                                                                                                                                                               |
| Estimated Time Needed | 3 minutes                                                                                                                                                                                                                                                                            |
| Dependency            | Accurate lidar data and camera data                                                                                                                                                                                                                                                  |
| Setup                 | Active Lidar sensor, activate camera, connect joystick                                                                                                                                                                                                                               |
| Procedure             | Open simulation world<br>Place the objects into desired locations<br>Run the movement code<br>Move the Sentinel to recognize objects and the world<br>Put images and lidar data together<br>Create 3D map using Rtabmap<br>Check if the generated map is matches the simulated world |
| Cleanup               | Close the simulation                                                                                                                                                                                                                                                                 |

|         TC_ID         |                                                                                                                                                          MM.3D.02                                                                                                                                                          |
|:---------------------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| Purpose               | Create 3D map of real life room                                                                                                                                                                                                                                                                                            |
| Requirements          | Joystick, Lidar, Camera                                                                                                                                                                                                                                                                                                    |
| Priority              | High                                                                                                                                                                                                                                                                                                                       |
| Estimated Time Needed | 4 minutes                                                                                                                                                                                                                                                                                                                  |
| Dependency            | Accurate lidar data and camera data                                                                                                                                                                                                                                                                                        |
| Setup                 | Active Lidar sensor, activate camera , connect joystick, activate motors                                                                                                                                                                                                                                                   |
| Procedure             | Connect raspberry pi to power<br>Open motors’ switch<br>Run the movement code from Sentinel<br>Run the movement code from Server <br>Launch Rtabmap<br>Move Sentinel to explore the room<br>Put images and lidar data together<br>Create 3D map using Rtabmap<br>Check if the generated map is matches the simulated world |
| Cleanup               | Close the Sentinel and code blocks                                                                                                                                                                                                                                                                                         |

### 3.6 Autonomous Mapping

|         TC_ID         |                                                                                                                                     AM.2D.01                                                                                                                                    |
|:---------------------:|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
|        Purpose        |                                                                                                                      2D mapping in simulation autonomously                                                                                                                      |
|      Requirements     |                                                                                                                                 Joystick, Lidar                                                                                                                                 |
|        Priority       |                                                                                                                                       High                                                                                                                                      |
| Estimated Time Needed |                                                                                                                                    3 minutes                                                                                                                                    |
|       Dependency      |                                                                                                                               Accurate lidar data                                                                                                                               |
|         Setup         |                                                                                                                      Active Lidar sensor, connect joystick                                                                                                                      |
|       Procedure       | Open simulation world<br>Place the objects into desired locations<br>Run Rviz2 <br>Run the autonomous movement code<br>Wait for the Sentinel to move around and recognize objects<br>Check if the generated 2D map is matches the simulated world<br>Check for possible crashes |
|        Cleanup        |                                                                                                                    Close the Simulation and other code blocks                                                                                                                   |

|         TC_ID         |                                                                                                                                                              AM.2D.02                                                                                                                                                             |
|:---------------------:|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| Purpose               | 2D mapping in a real room autonomously                                                                                                                                                                                                                                                                                            |
| Requirements          | Joystick, Lidar                                                                                                                                                                                                                                                                                                                   |
| Priority              | High                                                                                                                                                                                                                                                                                                                              |
| Estimated Time Needed | 4 minutes                                                                                                                                                                                                                                                                                                                         |
| Dependency            | Accurate lidar data                                                                                                                                                                                                                                                                                                               |
| Setup                 | Active Lidar sensor, connect joystick, activate motors                                                                                                                                                                                                                                                                            |
| Procedure             | Connect raspberry pi to power<br>Open motors’ switch<br>Run the autonomous movement code from Sentinel<br>Run the autonomous movement code from Server <br>Run Rviz2 <br>Wait for the Sentinel to move around and recognize objects<br>Check if the generated 2D map is matches the simulated world<br>Check for possible crashes |
| Cleanup               | Close the Sentinel and other code blocks                                                                                                                                                                                                                                                                                          |

|         TC_ID         |                                                                                                                          AM.3D.01                                                                                                                          |
|:---------------------:|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| Purpose               | 3D mapping in a simulation autonomously                                                                                                                                                                                                                    |
| Requirements          | Joystick, Lidar, Camera                                                                                                                                                                                                                                    |
| Priority              | High                                                                                                                                                                                                                                                       |
| Estimated Time Needed | 3 minutes                                                                                                                                                                                                                                                  |
| Dependency            | Accurate lidar data and camera data                                                                                                                                                                                                                        |
| Setup                 | Active Lidar sensor, activate camera , connect joystick                                                                                                                                                                                                    |
| Procedure             | Open simulation world<br>Place the objects into desired locations<br>Run Rviz2, Rtabmap <br>Run the autonomous movement code<br>Wait for the Sentinel to move around and recognize objects<br>Check if the generated 3D map is matches the simulated world |
| Cleanup               | Close the simulation and other code blocks                                                                                                                                                                                                                 |

|         TC_ID         |                                                                                                                                                   AM.3D.02                                                                                                                                                  |
|:---------------------:|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| Purpose               | 3D Mapping in real room autonomously                                                                                                                                                                                                                                                                        |
| Requirements          | Joystick, Lidar,Camera                                                                                                                                                                                                                                                                                      |
| Priority              | High                                                                                                                                                                                                                                                                                                        |
| Estimated Time Needed | 4 minutes                                                                                                                                                                                                                                                                                                   |
| Dependency            | Accurate lidar data and camera data                                                                                                                                                                                                                                                                         |
| Setup                 | Active Lidar sensor, activate camera , connect joystick, activate motors                                                                                                                                                                                                                                    |
| Procedure             | Connect raspberry pi to power<br>Open motors’ switch<br>Run the autonomous movement code from Sentinel<br>Run the autonomous movement code from Server <br>Run Rviz2, Rtabmap<br>Wait for the Sentinel to move around and recognize objects<br>Check if the generated 3D map is matches the simulated world |
| Cleanup               | Close the Sentinel and other code blocks                                                                                                                                                                                                                                                                    |
### 3.7 Object Detection
### 3.8 Simulation

## 4. Features To Be Not Tested

## 5. Pass/Fail Criteria
### 5.1 Manual Driving 

<div align="justify">The Sentinel must move in four directions without struggling. Also, the linear speed of the Sentinel must be adjustable.</div>

### 5.2 Autonomous Driving

<div align="justify">The Sentinel will use an autonomous movement algorithm that will handle driving without any crashes and explore the whole room that Sentinel has in it.</div>

### 5.3 Manual Mapping

<div align="justify">The algorithm should create at least 95% accurate 2D maps in a simulation environment and 90% accurate 2D maps in real life conditions while the Sentinel is driven by the user.</div>

<div align="justify">The 3D map creating algorithm should properly create objects in the correct location of themselves and place them accordingly with a maximum of 10% error margin in both simulation and real life conditions while the Sentinel is driven by the user. </div>

### 5.4 Autonomous Mapping

<div align="justify">The algorithm should create at least 95% accurate 2D maps in a simulation environment and 90% accurate 2D maps in real life conditions while the Sentinel is driven by the autonomous drive algorithm.</div>

<div align="justify">The 3D map creating algorithm should properly create objects in the correct location of themselves and place them accordingly with a maximum of 10% error margin  in both simulation and real life conditions while the Sentinel is driven by the autonomous drive algorithm. </div>

### 5.5 Object Detection

<div align="justify">The object detection algorithm must process frames fast enough to catch the camera stream, and must classify objects with respect to these images. The accuracy of classifying objects should have accuracy higher than 75%.</div>

### 5.6 Simulation 

<div align="justify">The simulation must mimic real world scenarios such as friction, objects, lidar data and camera view. Simulation and real world movement must be identical to each other. (For example if Sentinel turns with 45 degrees angle, the simulated car must also be turned with 45 degrees angle. </div>

## 6. Exit Criteria