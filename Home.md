# vs-rest-api wiki

## Table of contents

1. [Build-in endpoints](#build-in-endpoints-)

### Build-in endpoints [[&uarr;](#table-of-contents)]

| Name | Description |
| ---- | --------- |
| [/api/commands](#apicommands-) | Accesses commands.  |
| [/api/editor](#apieditor-) | Accesses resources of the active editor (tab).  |
| [/api/editors](#apieditors-) | Accesses resources of all opened editors.  |
| [/api/extensions](#apiextensions-) | Accesses resources of all known extensions.  |
| [/api/workspace](#apiworkspace-) | Accesses or manipulates resources, like files or folders, inside the current workspace.  |

#### /api/commands [[&uarr;](#build-in-endpoints-)]

Accesses commands.

| Method | Path | Description |
| ---- | --------- | --------- |
| GET | [[/api/commands|buildin_endpoints_get_commands]] | Gets a list of available commands. |
| POST | [[/api/commands/{command}|buildin_endpoints_post_commands_command]] | Executes a command. |

#### /api/editor [[&uarr;](#build-in-endpoints-)]

Accesses resources of the active editor (tab).

| Method | Path | Description |
| ---- | --------- | --------- |
| GET | [[/api/editor|buildin_endpoints_get_editor]] | Gets the active editor. |
| POST | [[/api/editor(/{file})|buildin_endpoints_post_editor_file]] | Opens an empty tab or a tab for a file inside the workspace. |

#### /api/editors [[&uarr;](#build-in-endpoints-)]

Accesses resources of all opened editors.

| Method | Path | Description |
| ---- | --------- | --------- |
| DELETE | [[/api/editor(/{id})|buildin_endpoints_delete_editors_id]] | Closes / hides an editor (tab). |
| GET | [[/api/editor|buildin_endpoints_get_editors]] | Gets all opened editors. |
| PATCH | [[/api/editor(/{id})|buildin_endpoints_patch_editors_id]] | Updates the content of an editor. |
| POST | [[/api/editor(/{id})|buildin_endpoints_post_editors_id]] | Sets an editor (tab) on focus. |
| PUT | [[/api/editor(/{id})|buildin_endpoints_put_editors_id]] | Saves the "dirty" / unsaved content of an editor (tab). |

#### /api/extensions [[&uarr;](#build-in-endpoints-)]

Accesses resources of all known extensions.

| Method | Path | Description |
| ---- | --------- | --------- |
| GET | [[/api/extensions|buildin_endpoints_get_extensions]] | Gets all known extensions. |
| POST | [[/api/extensions/{id}|buildin_endpoints_post_extensions_id]] | Activates an extension. |

#### /api/workspace [[&uarr;](#build-in-endpoints-)]

Accesses or manipulates resources, like files or folders, inside the current workspace.

| Method | Path | Description |
| ---- | --------- | --------- |
| DELETE | [[/api/workspace/{path}|buildin_endpoints_delete_workspace_path]] | Deletes a file or folder inside the workspace. |
| GET | [[/api/workspace(/{path})|buildin_endpoints_get_workspace_path]] | Lists a directory or returns the content of a file inside the workspace. |
| PATCH | [[/api/workspace/{path}|buildin_endpoints_patch_workspace_path]] | Updates an existing file inside the workspace. |
| POST | [[/api/workspace/{path}|buildin_endpoints_post_workspace_path]] | Creates a new file inside the workspace. |
| PUT | [[/api/workspace/{path}|buildin_endpoints_put_workspace_path]] | Saves the submitted content to a file inside the workspace. |
