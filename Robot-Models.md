Existing models of robots can be found under the `models` directory

Options used to drive *Pacer* are found in `vars.xml`. If this file is not present in the working directory, *Pacer* will not start.

# Robot Models
`Pacer` does **not** get its models from the `Moby` or `Gazebo` simulators. Instead, `Pacer` needs to be pointed to a file describing the model to control (see `example/control-moby/pacer-plugin.cpp`).  Make sure that the model used by Pacer (set by `robot` tag in `vars.xml` and relative to `$PACER_MODEL_PATH`).

Supported model formats:
*  SDF 
   *  see `example/models/*/model.sdf`
*  XML (Moby-only syntax)
   *  see `example/models/*/model.xml`

All settings used by `Pacer` are present in the init files: `vars.xml`