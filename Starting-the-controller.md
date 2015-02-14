
Existing models of robots can be found in the `models` directory

all XML used to import settings into Pacer are found in `INIT`

# Robot Models
*Pacer* does **not** get its models from the `Moby` or `Gazebo` simulators. Instead, *Pacer* needs to be pointed to an XML file describing the model to control.

Supported model formats:
*  SDF 
   *  see `MODELS/atlas.xml` and `MODELS/atlas_simple_shapes.sdf`
*  XML (Moby-only syntax)
   *  see `MODELS/links1.xml`
`Pacer` must import an xml to parse a robot model even if it is SDF (see `MODELS/atlas.xml`) all model data however is stored in (`MODELS/atlas_simple_shapes.sdf`) in this case.

# Init Files
`Pacer` will first parse file `INIT/startup.xml` where we specify the name of the robot that `Pacer` will import.

`<robot type="string">`robot\_name`</robot>`

`Pacer` will then import settings:

`INIT/startup-`robot_name`.xml`

and robot model

`MODELS/`robot_name`.xml`

if an imported setting does not exist, `Pacer` will throw a `CVarUtils::CVarException::CVarNonExistant` exception.
All possible settings are thus already present in the init files. (see `INIT/setup-*.xml`)