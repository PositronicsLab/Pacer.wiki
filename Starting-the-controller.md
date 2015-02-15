Existing models of robots can be found under the `models` directory

Options used to drive *Pacer* are found in `vars.xml`. If this file is not present in the working directory, *Pacer* will not start.

# Robot Models
*Pacer* does **not** get its models from the `Moby` or `Gazebo` simulators. Instead, *Pacer* needs to be pointed to a file describing the model to control (see `example/control-moby/pacer-plugin.cpp`).

Supported model formats:
*  SDF 
   *  see `example/models/*/model.sdf`
*  XML (Moby-only syntax)
   *  see `example/models/*/model.xml`

if an imported setting does not exist, *Pacer* will throw a `CVarUtils::CVarException::CVarNonExistant` exception.
All possible settings are thus already present in the init files. (see `init/setup-*.xml`)