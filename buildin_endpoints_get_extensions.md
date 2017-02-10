[[Home]] >> [[Build-in endpoints|Home#build-in-endpoints-]] >> [GET] /api/extensions

# [GET] /api/extensions

Gets all known extensions.

## Example

Request:

```http
GET /api/extensions
```

Possible response:

```http
Content-type: application/json; charset=utf-8
Content-encoding: gzip
X-Vscode-Restapi: 1.0.0
Date: Fri, 10 Feb 2017 15:47:35 GMT
Connection: keep-alive
Transfer-Encoding: chunked

{
    "code": 0,
    "data": [
        {
            "id": "mkloubert.vs-deploy",
            "isActive": true,
            "localPath": "C:\\Users\\mkloubert\\.vscode\\extensions\\mkloubert.vs-deploy-5.22.2",
            "path": "/api/extensions/mkloubert.vs-deploy"
        },
        {
            "id": "mkloubert.vs-remote-debugger",
            "isActive": false,
            "localPath": "C:\\Users\\mkloubert\\.vscode\\extensions\\mkloubert.vs-remote-debugger-1.9.9",
            "path": "/api/extensions/mkloubert.vs-remote-debugger"
        },
        {
            "id": "mkloubert.vs-script-commands",
            "isActive": true,
            "localPath": "C:\\Users\\mkloubert\\.vscode\\extensions\\mkloubert.vs-script-commands-1.4.2",
            "path": "/api/extensions/mkloubert.vs-script-commands"
        },
        {
            "id": "Telerik.nativescript",
            "isActive": true,
            "localPath": "C:\\Users\\mkloubert\\.vscode\\extensions\\Telerik.nativescript-0.6.1",
            "path": "/api/extensions/Telerik.nativescript"
        }
    ]
}
```
