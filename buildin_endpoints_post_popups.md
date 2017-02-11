[[Home]] >> [[Build-in endpoints|Home#build-in-endpoints-]] >> [POST] /api/popups

# [POST] /api/popups

Shows a popup in the editor.

[canExecute](https://mkloubert.github.io/vs-rest-api/interfaces/_contracts_.account.html#canexecute) property must be set to `(true)` for an user or guest in the settings to access the endpoint.

## Example

Request:

```http
POST /api/popups

{
  "message": "Select all in active editor?",
  "items": [
    {
      "title": "Yes!",
      "command": "editor.action.selectAll"
    }
  ],
  "type": "warning"
}
```

s. [ShowMessageOptions](https://mkloubert.github.io/vs-rest-api/interfaces/_api_popups_.showmessageoptions.html) for more information.

Possible response:

```http
Content-type: application/json; charset=utf-8
Content-encoding: gzip
X-Vscode-Restapi: 1.0.0
Date: Sat, 11 Feb 2017 00:44:20 GMT
Connection: keep-alive
Transfer-Encoding: chunked

{
    "code": 0
}
```
