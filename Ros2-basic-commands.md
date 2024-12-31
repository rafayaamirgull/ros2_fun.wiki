# Turtlesim Control with ROS 2

This project demonstrates how to use ROS 2 (Robot Operating System) to control a simulated turtle in the Turtlesim environment. Follow the steps below to set up and control the turtle.

## Prerequisites

- ROS 2 Humble Hawksbill installed on your system.
- Basic familiarity with ROS 2 commands and the terminal.

## Setup Instructions

1. **Source the ROS 2 Environment**

   To set up your environment for using ROS 2, run:

   ```bash
   source /opt/ros/humble/setup.sh
   ```
   This updates your shell with the necessary ROS 2 environment variables.

2. **Launch the Turtlesim Simulator**

    Start the Turtlesim simulator by running:
    ```bash
    ros2 run turtlesim turtlesim_node
    ```
    A new window will open with a graphical interface showing the turtle.

3. **Control the Turtle with Keyboard**
    Open a new terminal and run the following command to control the turtle using the keyboard:
    ```bash
    ros2 run turtlesim turtle_teleop_key
    ```
    Use the arrow keys to move the turtle around the screen.

4. **List Active Nodes**
    To see all active ROS 2 nodes, use:
    ```bash
    ros2 node list
    ```
    You should see nodes like /turtlesim and /teleop_turtle listed.

5. **Inspect Node Details**
    Get detailed information about the /teleop_turtle node by running:
    ```bash
    ros2 node info /teleop_turtle
    ```
    This will display details such as the topics it subscribes to and publishes.

6. **List Active Services**
    To view all active services in the ROS 2 system, use:
    ```bash
    ros2 service list
    ```
    You’ll see services like /spawn and /reset that are available for Turtlesim.


# Example Commands and Use Case
    After launching the simulator (turtlesim_node), you can control the turtle with turtle_teleop_key to simulate navigation.
    Use the ros2 node commands to debug and explore the nodes and services active in the system.

Troubleshooting
    If the turtlesim_node or turtle_teleop_key commands fail, ensure you have sourced the ROS 2 environment (source /opt/ros/humble/setup.sh).
    If the Turtlesim window doesn't appear, check your system's graphical display setup.
