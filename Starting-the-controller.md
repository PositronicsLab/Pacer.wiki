all code is assumed to be run from the `${build}` directory
all models are found in `${build}/MODELS`
all init XMLs are found in `${build}/INIT`

when you run a model in Moby with this controller you need to use the same model between Moby and the controller.

The controller does NOT get the model from Moby.

in order to run:

    moby-driver -p=libLinksPlugin.so MODELS/<robot_name>.xml

you will also need to set the value for the `robot` tag in `${build}/INIT/startup.xml` to `<robot_name>`


The controller will always read:

general startup file `startup.xml` in the `${build}/INIT` directory 

The robot tag will inform it to look for the startup and model file for `<robot_name>`:

robot-specific startup file: `startup-<robot_name>.xml` in the `${build}/INIT` directory 

robot model: `<robot_name>.xml` in the `${build}/MODELS` directory


`startup-<robot_name>.xml` contains all robot-specific information the plugin needs to control the `<robot_name>.xml` model.