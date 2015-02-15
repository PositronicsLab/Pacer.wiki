# Quick-start guide to simulating a robot
If running *Pacer* with a robotic simulator to simulate the dynamics of a robot, follow the guides below:

## Quick-start guide for *Pacer* using *Moby*

Assuming that *Moby* is installed on your (Linux) system, type the following in the directory containing your model:

The working directory is `<path_to_Pacer>/example/models/links-moby` in this example:

    <path_to_Pacer>/example/models/links-moby$ moby-driver -r -p=<path_to_Pacer>/build/libPacerMobyPlugin.so model.xml

The working directory contains `model.xml` which Pacer and Moby use to discover the robot's kinematic and inertial properties, and `vars.xml` which Pacer uses to set initialization parameters and internal variables that affect the behavior of the robot.

see descriptions of these variables [here]

## Quick-start guide for *Pacer* using *Gazebo*

    $ export GAZEBO_MODELS_PATH=${GAZEBO_MODELS_PATH}:<path_to_Pacer>/example/models
    $ export GAZEBO_PLUGIN_PATH=${GAZEBO_PLUGIN_PATH}:<path_to_Pacer>/build
    $ gzserver <path_to_Pacer>/example/models/links/links.world

The gazebo `.world` file tells gazebo to launch the *links* robot from the `<path_to_Pacer>/example/models/links` directory, then the `<path_to_Pacer>/example/models/links/model.sdf` file then tells *Gazebo* to use the `libPacerGazeboPlugin.so` to control the robot.  

The working directory is `<path_to_Pacer>/example/models/links-moby` in this example again because *Pacer* needs to find `model.sdf` and `vars.xml`.

## Quick-start guide for *Pacer* with no simulator:

To run *Pacer* without a simulator (for interfacing with robot hardware or a simulator API), see `<path_to_Pacer>/example/pacer/driver.cpp`:

    $ ./<path_to_Pacer>/build/PacerDriver <model(.sdf/.xml)> <vars.xml>

In this case, the working directory is not important as *Pacer* is pointed to the *model* and *variables* files as options 1 and 2, respectively.