Ensure the required dependencies are installed on your system (preferably with `OSG` enabled for `Moby`)

use cmake to configure the project with default settings (there are some addition build options accessible in `ccmake`)

make `Pacer` and ensure that both `libPacerPlugin.so` and `libPacer.(dylib/so)` built properly

## R. Links Demo
ensure that the `robot` tag in `INIT/startup.xml` is set to `<robot type="string">links</robot>`

then in the project base directory run:

`moby-driver -r -s=0.001 -p=`\<build directory\>`/libPacerPlugin.so MODELS/links.xml`

this should start the robot `R. Links` walking on a plane in Moby with visualization turned on.

The robot `MODELS/links.xml` in Moby is being controlled by `Pacer` which has imported setting from:

*   `MODELS/links.xml` (model)
*   `INIT/startup.xml` (generic settings file)
*   `INIT/startup-links.xml` (robot-specific settings file)

## Atlas Legs Demo

ensure that the `robot` tag in `INIT/startup.xml` is set to `<robot type="string">atlas</robot>`

then in the project base directory run:

`moby-driver -r -s=0.001 -p=`\<build directory\>`/libPacerPlugin.so MODELS/atlas.xml`

this should start the biped walking on a plane in Moby with visualization turned on.

The robot `MODELS/atlas.xml` in Moby is being controlled by `Pacer` which has imported setting from:

*   `MODELS/atlas.xml` (points Pacer and Moby to SDF model file)
*   `MODELS/atlas_simple_shapes.sdf` (robot model)
*   `INIT/startup.xml` (generic settings file)
*   `INIT/startup-atlas.xml` (robot-specific settings file)

