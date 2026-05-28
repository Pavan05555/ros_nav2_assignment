# testbed_navigation

Manual ROS2 Humble Nav2 package for the Testbed-T1.0.0 robot.

This package does not directly call `nav2_bringup`. It manually launches the required Nav2 components:

- `nav2_map_server` for map loading
- `nav2_amcl` for localization
- `nav2_planner` for global path planning
- `nav2_controller` with DWB for local path following
- `nav2_bt_navigator` for behavior-tree-based navigation
- `nav2_behaviors` for recovery behaviors
- `nav2_lifecycle_manager` for lifecycle activation

## Robot interface used

The provided simulation publishes:

| Item | Value |
|---|---|
| Laser scan | `/scan` |
| Odometry | `/odom` |
| Velocity command | `/cmd_vel` |
| Global frame | `map` |
| Odometry frame | `odom` |
| Base frame | `base_footprint` |
| Laser frame | `lidar_link_1` |

## Build

```bash
cd ~/assignment_ws
colcon build
source install/setup.bash
```

## Run simulation

Terminal 1:

```bash
source ~/assignment_ws/install/setup.bash
ros2 launch testbed_bringup testbed_full_bringup.launch.py
```

## Run full navigation

Terminal 2:

```bash
source ~/assignment_ws/install/setup.bash
ros2 launch testbed_navigation testbed_navigation_full.launch.py
```

## RViz steps

1. Set Fixed Frame to `map`.
2. Check that the map is visible.
3. If localization is not correct, use `2D Pose Estimate` and place the robot near `x=0`, `y=5`.
4. Use `Nav2 Goal` to send a goal.
5. The robot should plan a path and move using `/cmd_vel`.

## Independent component testing

Map only:

```bash
ros2 launch testbed_navigation map_loader.launch.py
```

Localization only, after map is running:

```bash
ros2 launch testbed_navigation localization.launch.py
```

Navigation only, after map and AMCL are running:

```bash
ros2 launch testbed_navigation navigation.launch.py
```

## Debug commands

```bash
ros2 topic list
ros2 topic echo /scan --once
ros2 topic echo /odom --once
ros2 run tf2_ros tf2_echo odom base_footprint
ros2 run tf2_ros tf2_echo map odom
ros2 lifecycle nodes
ros2 action list
```

Expected important topics:

```text
/map
/amcl_pose
/plan
/cmd_vel
/local_costmap/costmap
/global_costmap/costmap
```

## Notes

The robot is spawned at `x=0`, `y=5`, `yaw=0` in `spawn_testbed.launch.py`. AMCL parameters are configured with this as the initial pose. If the robot appears shifted in RViz, reset it using `2D Pose Estimate`.
