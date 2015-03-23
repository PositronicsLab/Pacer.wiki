## Quick start to using Pacer
Ensure the required dependencies are installed on your system (preferably with `OSG` enabled for `Moby`)

use cmake to configure the project with default settings (there are some additional build options accessible in `ccmake`)

Ensure that all parts of `Pacer` built properly.
## Setup

in the project base directory, run:

`source setup.sh`

This will point `Gazebo` and `Pacer` to the models and build directories.  `setup.sh` sets environment vars:
*     `PACER_MODEL_PATH` points to model directories where `Pacer` will import the robot kinematic and inertial information (`Pacer` does NOT get model information from the simulator)
*     `PACER_PLUGIN_PATH` points to the directory where the control plugins have been built
*     `GAZEBO_MODEL_PATH` 
*     `GAZEBO_PLUGIN_PATH` where the gazebo model plugin `libPacerGazeboPlugin.so` has been built

## R. Links (Quadruped) Demo
navigate to directory:

`$PACER_MODEL_PATH/links`

to run Pacer in `Gazebo`:

`$  gazebo links.world`

this will start the robot `R. Links` walking on a ground plane in `Gazebo` with visualization turned on.  To run without visualization use: `gzsever links.world` and view with `gzclient`.

to run Pacer in `Moby`:

`$  moby-driver -r -s=0.001 -p=$PACER_HOME/build/example/interfaces/libPacerMobyPlugin.so model.xml`

OR

`$  moby-driver -r -s=0.001 -p=$GAZEBO_PLUGIN_PATH/libPacerMobyPlugin.so model.xml`

this will start the robot `R. Links` walking on a plane in Moby with visualization turned on.

REQUIRED: `Pacer` will read the file `./vars.xml` in the working directory on startup.  This file sets parameters in all controller plugins, as well as telling `Pacer` which plugins to load. 

## Biped

navigate to directory:

`$PACER_MODEL_PATH/atlas`

to run Pacer in `Gazebo`:

`$ gazebo links.world`

this will start `Atlas` walking on a ground plane in `Gazebo` with visualization turned on.  To run without visualization use: `gzsever links.world` and view with `gzclient`.

to run Pacer in `Moby`:

`$  moby-driver -r -s=0.001 -p=$PACER_HOME/build/example/interfaces/libPacerMobyPlugin.so model.xml`

OR

`$  moby-driver -r -s=0.001 -p=$GAZEBO_PLUGIN_PATH/libPacerMobyPlugin.so model.xml`

this will start the robot `Atlas` walking on a plane in Moby with visualization turned on.

REQUIRED: `Pacer` will read the file `./vars.xml` in the working directory on startup.  This file sets parameters in all controller plugins, as well as telling `Pacer` which plugins to load. 
