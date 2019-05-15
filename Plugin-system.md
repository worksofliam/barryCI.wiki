barryCI (**version 2**) will consist of a stripped down version of barryCI with plugins added on top. barryCI 1 had the GitHub integration built-in. barryCI 2 will have the GitHub integration separated into a plugin.

Plugins will sit inside the plugins folder, which is created on startup if it does not exist. Each plugin is a single class and will be pulled in when barryCI starts up.

---

### Required fields

Each plugin requires the following fields in their plugin class:

* `name` for the name of their plugin.

### Events

Here is a list of events (which would be the name of the method in your class) which will be triggered. All methods can be `async` functions.

* `constructor()` - this is a good place to setup any default configs for your plugin.
* `load({express})` - called when the plugin is loaded after it has been initialized. An object with the express object is passed so your plugin can create callable APIs.
* `preClone({buildInfo})` - called before a clone happens.
* `postClone({buildInfo})` - called after the clone
* `preBuild({buildInfo})` - called before the build
* `postBuild({buildInfo, stderr})` - called after a build. If `stderr` is undefined, build was successful.

### Classes

* [`buildInfo`](https://github.com/worksofbarry/barryCI/blob/plugin/src/classes/BuildInfo.js)

---

### Example

If your plugin needs to store configuration, use the `plugins` attribute in the barryCI config. barryCI 2 has UI to edit configuration stored in the global config file.

```
var Config = require('../src/appConfig');
var data = Config.dataSet.plugins;

var cicd = require('../src/cicd');

module.exports = class SimpleBuildPlugin {
  constructor() {
    this.name = 'SimpleConfig';

    console.log(this.name + ' loaded.');
  }

  async load(object) {
    if (data[this.name] === undefined) {
      data[this.name] = {
        name: 'Barry',
        age: '21'
      };
      
      await Config.save();
    }
  }
}
```