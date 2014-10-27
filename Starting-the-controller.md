all code is assumed to be run from the repo base directory `Pacer`.
all models are found in `MODELS`
all init XMLs are found in `INIT`

when a model is loaded into `Moby` with in Moby with this controller you need to use the same model between Moby and the controller.

The controller does NOT get the model from Moby.

in order to run:

    moby-driver -p=libLinksPlugin.so MODELS/<robot_name>.xml

you will also need to set the value for the `robot` tag in `INIT/startup.xml` to `<robot_name>`


The controller will always read:

general startup file `startup.xml` in the `INIT` directory 

The robot tag will inform it to look for the startup and model file for `<robot_name>`:

robot-specific startup file: `startup-<robot_name>.xml` in the `${build}/INIT` directory 

robot model: `<robot_name>.xml` in the `MODELS` directory


`startup-<robot_name>.xml` contains all robot-specific information the plugin needs to control the `<robot_name>.xml` model.