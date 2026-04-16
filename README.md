# garmi_description

ROS 2 description package for the GARMI robot model contained in this directory.

## Build

```bash
cd ~/ros2_ws/src
ln -s /home/hassouna/Downloads/RIG2026-main/demo/assets garmi_description
cd ..
colcon build --packages-select garmi_description
source install/setup.bash
```

## Launch

```bash
ros2 launch garmi_description display.launch.py
```

The default launch target is `urdf/garmi_raw.urdf` because it includes the visual meshes, and the launch file opens RViz with `rviz/display.rviz`.

To launch the control-oriented URDF instead:

```bash
ros2 launch garmi_description display.launch.py \
  model:=$(ros2 pkg prefix garmi_description)/share/garmi_description/urdf/garmi.urdf
```
