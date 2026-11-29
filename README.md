# Autonomous Driving in Simulation: Person Detection and Obstacle Avoidance (ROS 2, C++)

A perception and control pipeline that lets a simulated mobile robot drive through a track marked by cones and stop when a pedestrian is in front of it. Built in C++ with ROS 2, OpenCV and Gazebo as the final assignment of the course *Robot Software Practicals (RO47003)* at TU Delft.

> **Note on the source code:** the code is not published here because of the course's academic integrity policy. This page describes the design, the results and what I learned.

<!-- ADD HERE: demo video or GIF of the full run (robot driving, steering, stopping for the pedestrian) -->
<!-- ![Demo](media/demo.gif) -->

## What the system does

The robot (a simulated Mirte platform) has an RGB camera and a depth camera. The goal is to drive along a path outlined by cones without hitting an obstacle or a person:

- **Drive forward** when the way is clear.
- **Steer away** from the closest cone when it is near and in front of the robot.
- **Stop completely** when a pedestrian is close, and stay stopped.

## Architecture

The system is made of three ROS 2 nodes that communicate through topics.

| Node | Input | Output | Role |
|---|---|---|---|
| `opencv_person_detector_node` (my work) | RGB camera image | 2D person bounding boxes, annotated image | Finds people in the image |
| `pcl_obstacle_detector_node` (provided by the course) | Depth pointcloud | 3D obstacle bounding boxes | Finds cones and other obstacles |
| `control_barrel_world_node` (my work) | Person boxes and obstacle boxes | Velocity command | Decides how the robot moves |

Data flow: camera image → person detector → pedestrian boxes → controller → velocity command. In parallel: depth pointcloud → obstacle detector → 3D obstacle boxes → controller.

<!-- ADD HERE: rqt_graph screenshot -->
<!-- ![rqt graph](media/rqt_graph.png) -->

## How it works

### Person detection (`opencv_person_detector`)

- Uses OpenCV's **HOG (Histogram of Oriented Gradients) descriptor with the pre-trained linear SVM people detector**. This is a classical computer vision method, not a neural network.
- Every incoming image is converted to an OpenCV matrix, searched for people at multiple scales, and the detections are published as standard `vision_msgs` 2D bounding boxes.
- A second output stream shows the image with red rectangles around detected people, for visual debugging in RViz.
- The detector is configured once at start-up and reused for every frame, to avoid repeating expensive setup work.

<!-- ADD HERE: RViz screenshot with the red detection box -->
<!-- ![Person detection](media/person_detection.png) -->

### Control (`control_barrel_world`)

- **Obstacle logic:** from the 3D obstacle detections, only the ones in front of the robot and within a short range are considered. The closest one decides the steering direction: an obstacle on the left makes the robot steer right, and the other way around.
- **Pedestrian logic:** the size of a person's bounding box in the image is used as a simple proxy for distance. When a box is large enough, the robot brakes. This state is latched, so the robot does not start driving again.
- **Structure:** the two input callbacks only store what they learned. A single timer-driven function combines the stored state with a fixed priority (person first, then obstacle, then free driving) and publishes the velocity command at a steady rate. This avoids conflicting commands from different callbacks.
- **Tunable speeds:** forward and turning speeds are ROS parameters, so they can be changed at launch time without recompiling.

<!-- ADD HERE: video of the robot steering around cones and stopping for a pedestrian -->

## Results

<!-- Fill in with what you observed, for example: -->
<!-- - The robot starts driving after launch and steers away from cones. -->
<!-- - Pedestrians are detected when fully visible and close enough; the robot stops and stays stopped. -->
<!-- - Control commands are published at a steady 10 Hz. -->

## Technologies

| Area | Tools |
|---|---|
| Language | C++17 |
| Robotics framework | ROS 2 (nodes, topics, launch files, parameters, `colcon`) |
| Vision | OpenCV (HOG + SVM), `cv_bridge` |
| Messages | `sensor_msgs`, `vision_msgs`, `geometry_msgs` |
| Simulation and tools | Gazebo, RViz, `rqt_graph` |
| Workflow | Git, Pixi environment, Linux |

## What I learned

- Structuring a ROS 2 system as small nodes with clear inputs and outputs, and splitting each node into a header, an implementation file and a minimal `main`.
- Writing callbacks correctly, including object lifetimes, why subscriptions and timers must be stored as members, and why a single-threaded executor makes shared state between callbacks safe.
- Converting between ROS and OpenCV image types, and between OpenCV rectangles and ROS bounding-box messages (corner-based versus center-based boxes, coordinate conventions).
- Reading compiler and launch errors, and debugging a system with several nodes using topic tools and RViz.
- The limits of classical detection: HOG needs a fully visible person of sufficient size in the image, which directly shapes how the robot can be controlled.

## Possible improvements

- Replace the HOG detector with a learned detector (for example a small CNN-based model) for better robustness and range.
- Estimate the real distance to a person (for example by fusing the depth data) instead of using the bounding-box size.
- Handle stale data (stop if no detections arrive for some time) and use a state machine instead of simple flags.
- Resume driving after a pedestrian has left, with a safety margin.

## Context

Individual final assignment for *Robot Software Practicals (RO47003)*, MSc Robotics, TU Delft. The simulator environment and the PCL-based obstacle detector were provided by the course. The person detector, the controller, the launch setup and the integration are my own work.
