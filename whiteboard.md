[[Home]] >> Whiteboard

# Whiteboard

A "whiteboard" is a virtual document that can be used to store information about the current project, e.g. 

```json
{
    "rest.api": {
        // ...

        "whiteboard": {
            "dir": "./myWhiteBoardRevisionFiles"
        }
    }
}
```

| Name | Description |
| ---- | --------- |
| `dir` | The directory where all revision files should be stored. If not defined, all revisions will be stored in memory and will be lost, when the editor is closed. |
| `isActive` | Indicates if "whiteboard" feature is active or not. Default: `(true)` |

## Endpoints

### DELETE /api/whiteboard

Deletes the whiteboard and all its revisions.

[canDelete](https://mkloubert.github.io/vs-rest-api/interfaces/_contracts_.account.html#candelete) property must be set to `(true)` for an user or guest in the settings to access the endpoint.

#### Example

```http
DELETE /api/whiteboard
```

Possible response:

```http
Connection: keep-alive
Date: 2017 Feb 19 18:04:18
Transfer-Encoding: chunked
X-Vscode-Restapi: 1.16.0

{
    "code": 0
}
```

#### Other responses

| Code | Description |
| ---- | --------- |
| `403` | User has no right to delete the whiteboard.  |
| `404` | Whiteboard is not available.  |

### GET /api/whiteboard(/revision)

Gets the current (or a specific) revision of the whiteboard.

#### Get current

```http
GET /api/whiteboard
```

Possible response:

```http
Connection: keep-alive
Content-Type: text/markdown; charset=utf-8
Date: 2017 Feb 19 18:04:18
Transfer-Encoding: chunked
X-Vscode-Restapi: 1.16.0
X-Vscode-Restapi-Revision: 0
X-Vscode-Restapi-Title: My whiteboard

# My project

This is a sample whiteboard document written in Markdown
```

#### Get specific revision

```http
GET /api/whiteboard/3
```

Possible response:

```http
Connection: keep-alive
Content-Type: text/markdown; charset=utf-8
Date: 2017 Feb 19 18:04:18
Transfer-Encoding: chunked
X-Vscode-Restapi: 1.16.0
X-Vscode-Restapi-Revision: 3
X-Vscode-Restapi-Title: My whiteboard

# My project

This is a sample whiteboard document written in Markdown, Version 4
```

#### Other responses

| Code | Description |
| ---- | --------- |
| `404` | Whiteboard is not available or there is currently no (mathcing) document available.  |

