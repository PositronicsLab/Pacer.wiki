The library `Pacer` uses a modular *plugin* framework for perception, planning and control tools.  

To add capabilities to the robot, add a plugin to `Pacer`.  

## Writing a Plugin

See currently existing plugins.

All plugins are of the form
```
#include <Pacer/controller.h>
std::string plugin_namespace;

/*
 YOUR CODE HERE
*/

void Update(const boost::shared_ptr<Pacer::Controller>& ctrl, double t){
/*
 YOUR CODE HERE
*/
}

#include "register-plugin"
```

where `register-plugin` contains the basic code needed to register the plugin within `Pacer`.
## Using a plugin

`Pacer` is made aware of plugin names, file-paths, and parameters by reading the `vars.xml` file in your working directory.  First, it determines which plugins to load and use based on the `<plugin>` tag

```
<plugin>
  <id type="string">  plugin1       plugin2</id>
  <file type="string">libplugin1.so libplugin2.so</file>
  <active type="bool">true          true </active>
</plugin>
```

the plugin `file` is found relative to environment variable `$PACER_PLUGIN_PATH`
`Pacer` only attempts to load plugins that have `active` set as `true`
The plugin `id` tells the plugin its parameter namespace, this means it will look in the XML for a tag corresponding to its `id`:

```
<plugin1>
  <real-time-factor type="double">1</real-time-factor>
  <priority type="double">1</priority>
</plugin1>
```

every plugin must have a tag for its `real-time-factor` and  `priority`

*  The plugin calls its update function once every `real-time-factor` controller iterations
*  All plugins of the same `priority` number (integer value between `[0..10]`) are called *asynchronously*, while different `priority` values are handled in order from least to greatest.

To add a new plugin:
*   compile the plugin
*   place it in `$PACER_MODEL_PATH`
*   Add your plugin `id` and `file`name to the `<plugin>` tag and set `active` to `true` in the parameters file `vars.xml`
*   Add the your plugin `id` tag to the XML as well with any necessary variables (of type string/double/bool)
