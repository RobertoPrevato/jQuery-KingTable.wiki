The KingTable widget can be used in [Electron](http://electron.atom.io/) and NodeJs without problems. Its modules are defined using R.js; therefore even if they don't contain **module.exports**, they can be used, by simply making the R command globally available, together with jQuery, Lodash and the tool for localization (localization can be skipped).
```html
    <script>
    (function () {
      //make lodash, jQuery and R globally available
      window._  = require("./scripts/libs/lodash.js");
      window.$  = window.jQuery = require("./scripts/libs/jquery.js");
      window.I  = require("./scripts/libs/i.js"); // utility for localization
      window.R = require("./scripts/libs/r.js");
      R.debug = true; //activate debugger
    })();
    </script>
    <!--simply load the plugin-->
    <script src="scripts/libs/plugins/jquery.kingtable.js"></script>
```
As a side note, I am well aware that the default, recognized way to define modules in NodeJs is to use _require_ and _module.exports_; and about the existence of _browserify_; but I personally prefer to define modules without having to worry about module.exports and the diffences between browser handling of scripts, and NodeJs.

R.js allows to define modules without polluting the global namespace with undesired global variables; but must be globally available itself.