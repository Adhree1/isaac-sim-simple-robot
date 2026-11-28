# isaac-sim-simple-robot

A small differential-drive robot I built in NVIDIA Isaac Sim 4.x to learn the simulator and its ROS 2 bridge. It streams LiDAR scans and TF to ROS 2 Jazzy, and I view them in RViz.

## The robot

- A box chassis made from USD primitives, with four wheels. The two rear wheels are driven and the two front wheels are passive.
- Each wheel is on a revolute joint. The rear joints have angular velocity drives, and I tuned the damping so it drives smoothly.
- An RGB camera and a 2D PhysX LiDAR sit on a sensor frame, attached to the chassis with fixed joints so they move with the body.

## ROS 2 side

An OmniGraph action graph publishes:

- `/scan` (`sensor_msgs/LaserScan`) from the LiDAR
- `/tf` and `/tf_static`

I checked the TF tree and the scan in RViz while the sim was running.

## Not done yet

- Driving it from `/cmd_vel`
- Publishing wheel odometry
- slam_toolbox, then Nav2

## Setup

Isaac Sim 4.x with the ROS 2 bridge extension enabled, ROS 2 Jazzy, Ubuntu 24.04, RTX 4060 laptop.

MIT licensed.
