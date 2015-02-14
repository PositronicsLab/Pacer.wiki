Existing models of robots can be found under the `models` directory

Options used to drive *Pacer* are found in `vars.xml`. If this file is not present in the working directory, *Pacer* will not start.

# Robot Models
*Pacer* does **not** get its models from the `Moby` or `Gazebo` simulators. Instead, *Pacer* needs to be pointed to a file describing the model to control.

Supported model formats:
*  SDF 
   *  see `models/atlas.xml` and `models/atlas_simple_shapes.sdf`
*  XML (Moby-only syntax)
   *  see `models/links1.xml`
Note that *Pacer* must import an XML file to parse a robot model *even if it is SDF* (see `models/atlas.xml`) all model data however is stored in (`models/atlas_simple_shapes.sdf`) in this case.

# Init Files
*Pacer* will first parse file `init/startup.xml` where we specify the name of the robot that *Pacer* will import.

`<robot type="string">`robot\_name`</robot>`

*Pacer* will then import settings:

`init/startup-`robot_name`.xml`

and robot model

`models/`robot_name`.xml`

if an imported setting does not exist, *Pacer* will throw a `CVarUtils::CVarException::CVarNonExistant` exception.
All possible settings are thus already present in the init files. (see `init/setup-*.xml`)