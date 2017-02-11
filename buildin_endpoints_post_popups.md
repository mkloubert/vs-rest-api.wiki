[[Home]] >> [[Build-in endpoints|Home#build-in-endpoints-]] >> [POST] /api/popups

# [POST] /api/popups

Shows a popup in the editor.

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
