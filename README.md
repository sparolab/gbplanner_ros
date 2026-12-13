# GBPlanner 3 for SPARO Lab

[GBPlanner 3](https://github.com/ntnu-arl/gbplanner_ros) (OmniPlanner, Autonomous Robots Lab, NTNU), the graph-based
exploration planner, with the packages it needs, for **ROS 1 Noetic** and **ROS 2 Jazzy** in one repository.
A fork of [ntnu-arl/gbplanner_ros](https://github.com/ntnu-arl/gbplanner_ros) (branch `gbplanner3`).

```
ros1/   ROS 1 Noetic: upstream, unchanged
          gbplanner/ planner_common/ map_manager/ ...   ntnu-arl/gbplanner_ros     f9904bb (gbplanner3)
          pci_general/                                  ntnu-arl/pci_general       91fee4a
          adaptive_obb_ros/                             ntnu-arl/adaptive_obb_ros  7a6a9f2
          voxblox/                                      ntnu-arl/voxblox           d1db0e1
ros2/   ROS 2 Jazzy: the same packages ported (rclcpp, ament, tf2), plus ros1_compat (the small
        ROS 1 -> ROS 2 shim the port uses: parameters, timers, logging)
```

catkin and colcon honour each other's ignore markers (`CATKIN_IGNORE`, `COLCON_IGNORE`), so neither tree carries a
tracked one: mark the tree you do not build with a local marker (below).

## Install

### ROS 1 (Noetic)

```bash
sudo apt install python3-catkin-tools python3-vcstool libgoogle-glog-dev git-lfs \
    ros-noetic-joy ros-noetic-twist-mux ros-noetic-interactive-marker-twist-server ros-noetic-octomap-msgs ros-noetic-octomap-ros
mkdir -p ~/gbplanner_ws/src && cd ~/gbplanner_ws/src
git clone https://github.com/sparolab/gbplanner_ros.git
vcs import < gbplanner_ros/ros1/deps.repos          # BehaviorTree.CPP and the catkin helpers (catkin_simple, eigen_catkin, minkindr, ...)
touch gbplanner_ros/ros2/CATKIN_IGNORE                # catkin: skip the ROS 2 tree
cd .. && catkin config --extend /opt/ros/noetic -DCMAKE_BUILD_TYPE=Release && catkin build
source devel/setup.bash
```

The upstream simulators (SMB, RotorS, Gazebo worlds) are in `ros1/vcstool/packages.repos` (`src/sim/*`).

### ROS 2 (Jazzy)

```bash
sudo apt install python3-colcon-common-extensions python3-vcstool libgoogle-glog-dev libgflags-dev \
    libprotobuf-dev protobuf-compiler libzmq3-dev ros-jazzy-pcl-ros ros-jazzy-grid-map ros-jazzy-behaviortree-cpp \
    ros-jazzy-interactive-markers ros-jazzy-tf2-geometry-msgs ros-jazzy-tf2-eigen
mkdir -p ~/gbplanner_ws/src && cd ~/gbplanner_ws/src
git clone https://github.com/sparolab/gbplanner_ros.git
vcs import < gbplanner_ros/ros2/deps.repos          # mav_comm (ros2)
git -C mav_comm apply ../gbplanner_ros/ros2/patches/mav_comm.patch   # mav_msgs headers where rosidl exports them
touch gbplanner_ros/ros1/COLCON_IGNORE                # colcon: skip the ROS 1 tree
touch mav_comm/{mav_comm,mav_planning_msgs,mav_state_machine_msgs,mav_system_msgs}/COLCON_IGNORE
cd .. && colcon build --cmake-args -DCMAKE_BUILD_TYPE=Release
source install/setup.bash
```

## Run

### ROS 1 (Noetic)

```bash
roslaunch gbplanner ugv_gzc_urban_exploration.launch        # SMB in the Gazebo urban world (simulators above)
rosservice call /planner_control_interface/std_srvs/automatic_planning
```

### ROS 2 (Jazzy)

```bash
ros2 launch gbplanner gbplanner_ros2.launch.py config_folder:=ugv/gzc/urban_exploration \
    odometry_topic:=/odometry pointcloud_topic:=/pointcloud
ros2 service call /planner_control_interface/std_srvs/automatic_planning std_srvs/srv/Trigger
```

The ROS 2 launch reads the same config folders as ROS 1 (`gbplanner/config/<config_folder>/`): the YAML files are
converted to ROS 2 parameters at launch time.

## Data

### Input

| Topic | Type | |
|---|---|---|
| `odometry` | `nav_msgs/Odometry` | robot pose and velocity (`odometry_topic`) |
| `pointcloud` | `sensor_msgs/PointCloud2` | depth sensor, fused into the voxblox map (`pointcloud_topic`) |
| `/tf`, `/tf_static` | `tf2_msgs/TFMessage` | from the map frame to the sensor frame (frames set in the config folder) |

Start, stop and homing are services of the planner control interface, e.g.
`/planner_control_interface/std_srvs/automatic_planning`, `.../stop` and
`.../homing_trigger` (all `std_srvs/Trigger`).

### Output

| Topic | Type | |
|---|---|---|
| `command/trajectory` | `trajectory_msgs/MultiDOFJointTrajectory` | path for the robot's controller (`trajectory_topic`) |
| `/gbplanner_path` | `nav_msgs/Path` | the current path |
| `/robot_status` | `planner_msgs/RobotStatus` | planner and robot state |
| `vis/*` | `visualization_msgs/MarkerArray` | graph, best path, global graph, map for RViz |

## License

BSD-3-Clause, as upstream ([`ros1/LICENSE`](ros1/LICENSE)): gbplanner_ros, pci_general and adaptive_obb_ros by the
Autonomous Robots Lab (NTNU), voxblox by the Autonomous Systems Lab (ETH Zurich). The ROS 2 port keeps these licenses.
