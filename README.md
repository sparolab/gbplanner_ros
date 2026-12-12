# GBPlanner 3 for ROS 1 and ROS 2

A fork of [ntnu-arl/gbplanner_ros](https://github.com/ntnu-arl/gbplanner_ros) (branch `gbplanner3`) that keeps the
graph-based exploration planner [GBPlanner 3](https://github.com/ntnu-arl/gbplanner_ros) and the packages it needs
for both ROS versions in one repository.

```
ros1/   ROS 1 Noetic: upstream, unchanged
          gbplanner/ planner_common/ map_manager/ ...   ntnu-arl/gbplanner_ros     f9904bb (gbplanner3)
          pci_general/                                  ntnu-arl/pci_general       91fee4a
          adaptive_obb_ros/                             ntnu-arl/adaptive_obb_ros  7a6a9f2
          voxblox/                                      ntnu-arl/voxblox           d1db0e1
ros2/   ROS 2 Jazzy: the same packages ported (rclcpp, ament, tf2), plus ros1_compat (the small
        ROS 1 -> ROS 2 shim the port uses: parameters, timers, logging)
```

Each side builds alone: `ros1/` is ignored by colcon (`COLCON_IGNORE`) and `ros2/` by catkin (`CATKIN_IGNORE`), so
the repository can sit in either workspace.

```bash
# ROS 1 (catkin): with the ethz-asl catkin helpers (catkin_simple, eigen_catkin, glog_catkin, minkindr, ...)
catkin build gbplanner pci_general
# ROS 2 (colcon)
colcon build --packages-up-to gbplanner pci_general
```

Used by [CUTE-Planner](https://github.com/sparolab/CUTE-Planner).

## License

BSD-3-Clause, as upstream ([`ros1/LICENSE`](ros1/LICENSE)): gbplanner_ros, pci_general and adaptive_obb_ros by the
Autonomous Robots Lab (NTNU), voxblox by the Autonomous Systems Lab (ETH Zurich). The ROS 2 port keeps these licenses.
