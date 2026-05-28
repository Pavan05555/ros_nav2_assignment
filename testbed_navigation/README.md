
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

## Notes

The robot is spawned at `x=0`, `y=5`, `yaw=0` in `spawn_testbed.launch.py`. AMCL parameters are configured with this as the initial pose. If the robot appears shifted in RViz, reset it using `2D Pose Estimate`.
