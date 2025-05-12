## Installation

### Computer

- <a href="https://docs.ros.org/en/jazzy/Installation.html">Install the Robot Operating System.</a>

- <a href="https://docs.docker.com/get-started/get-docker/">Install Docker.</a>

- Source ROS dependencies.

  ```bash
  source /opt/ros/jazzy/setup.bash
  ```

- Clone the repository.

  ```bash
  git clone https://github.com/CankayaUniversity/ceng-407-408-2024-2025-Sentinel-Autonomous-Discovery-Vehicle.git Sentinel

  cd Sentinel
  ```

- Initialize submodules.

  ```bash
  git submodule update --init --recursive
  ```

- Change to the directory to install computer packages.

  ```bash
  cd sentinel.computer
  ```

- Install workspace-specific ROS dependencies.

  ```bash
  rosdep update && rosdep install --from-paths src --ignore-src -r -y
  ```

- Create a Python virtual environment and install dependencies (necessary for installing pip-only dependencies).

  ```bash
  python3 -m venv .venv --system-site-packages --symlinks

  touch ./.venv/COLCON_IGNORE # Make sure that colcon does not try to build the venv

  source .venv/bin/activate

  pip3 install -r requirements.txt
  ```

- Build ROS packages.

  ```bash
  colcon build
  ```

- Start Docker Containers

  ```bash
  docker compose up -d
  ```

- Run.

  ```bash
  source install/setup.bash

  ros2 launch sentinel robot.launch.py
  # ros2 launch sentinel sim.launch.py # For launching simulation
  ```

### Vehicle

- <a href="https://docs.ros.org/en/jazzy/Installation.html">Install the Robot Operating System.</a>

- <a href="https://github.com/raspberrypi/libcamera?tab=readme-ov-file#getting-started">Install Libcamera.</a>

- <a href="https://github.com/YDLIDAR/YDLidar-SDK?tab=readme-ov-file#installation">Install YDLidar-Sdk.</a>

- Source ROS dependencies.

  ```bash
  source /opt/ros/jazzy/setup.bash
  ```

- Clone the repository.

  ```bash
  git clone https://github.com/CankayaUniversity/ceng-407-408-2024-2025-Sentinel-Autonomous-Discovery-Vehicle.git Sentinel

  cd Sentinel
  ```

- Initialize submodules.

  ```bash
  git submodule update --init --recursive
  ```

- Change to the directory to install vehicle packages.

  ```bash
  cd sentinel.vehicle
  ```

- Install workspace-specific ROS dependencies.

  ```bash
  rosdep update && rosdep install --from-paths src --ignore-src -r -y
  ```

- Build ROS packages.

  ```bash
  colcon build
  ```

- Run.

  ```bash
  source install/setup.bash

  ros2 launch sentinel robot.launch.py
  ```

### Frontend 

- Download NodeJS & Npm.

  ```bash
    sudo apt update
    sudo apt install nodejs npm -y
  ```

- Install rosbridge to connect ROS from the Web.

  ```bash
    sudo apt install ros-jazzy-rosbridge-suite
  ```

- Clone the repository.

  ```bash
  git clone https://github.com/CankayaUniversity/ceng-407-408-2024-2025-Sentinel-Autonomous-Discovery-Vehicle.git -b sentinel-frontend Sentinel-Frontend
  ```

- Change to the directory to install npm packages.

  ```bash
  cd Sentinel-Frontend
  ```

- Install packages (use force to resolve conflicting peer dependencies).

  ```bash
  npm install --force
  ```
- Make sure that you are on the same LAN with the ROS server.

- Start the Application.

  ```bash
  npm run dev
  ```
