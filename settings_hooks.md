[[Home]] >> [[Settings|Home#settings-]] >> Hooks

# Hooks

Hooks are scripts that are called after a successful call of an API endpoint.

First define the script in your settings:

```json
{
    "rest.api": {
        // ...

        "hooks": {
            "(workspace)(\\.)(delete)": {
                "script": "./my-hook.js",
                "options": 5979
            }
        }

        // ...
    }
}
```

In this example `./my-hook.js` will be called, after a `delete` operation has been made on the `workspace` endpoint.

The format of a hook name is `endpoint`.`http-method`.

The script should look like this:

```javascript
exports.onHook = function(args) {
    // access VS Code API (s. https://code.visualstudio.com/Docs/extensionAPI/vscode-api)
    var vscode = require('vscode');
    
    // access Node.js API provided by VS Code
    // s.  (s. https://nodejs.org/api/)
    var fs = require('fs');
    
    // access an own module
    var myModule = require('./my-module.js');
    
    // access a module used by the extension:
    // s. https://mkloubert.github.io/vs-rest-api/modules/_helpers_.html
    var helpers = args.require('./helpers');
    // s. https://mkloubert.github.io/vs-rest-api/modules/_host_helpers_.html
    var hostHelpers = args.require('./host/helpers');
    
    // access a module that is part of the extentsion
    // s. https://github.com/mkloubert/vs-rest-api/blob/master/package.json
    var glob = args.require('glob');
    
    // access the data from the settings
    // from the example above this is: 5979
    var opts = args.options;
    
    // share / store data (while current session)...
    // ... for this script
    var myState = args.state;
    args.state = new Date();
    // ... with other scripts of this type
    args.globalState['myValidator'] = new Date();
    // ... with the whole workspace
    args.workspaceState['myValidator'] = new Date();


    // ...
}
```

You can return a [Promise](https://github.com/Microsoft/vscode-extension-vscode/blob/master/thenable.d.ts) for async executions or nothing for sync executions.

The `args` parameter uses the [ApiHookExecutorArguments](https://mkloubert.github.io/vs-rest-api/interfaces/_contracts_.apihookexecutorarguments.html) interface.
