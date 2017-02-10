[[Home]] >> [[Build-in endpoints|Home#build-in-endpoints-]] >> [GET] /api/commands

# [GET] /api/commands

Gets a list of available commands.

## Example

```http
GET /api/commands
```

Possible result:

```http
Content-type: application/json; charset=utf-8
Content-encoding: gzip
X-Vscode-Restapi: 1.0.0
Date: Wed, 08 Feb 2017 18:40:42 GMT
Connection: keep-alive
Transfer-Encoding: chunked

{
    "code": 0,
    "data": [
        {
            "name": "editor.action.selectAll",
            "path": "/api/commands/editor.action.selectAll"
        },
        {
            "name": "editor.action.selectAllMatches",
            "path": "/api/commands/editor.action.selectAllMatches"
        },
        {
            "name": "editor.action.selectHighlights",
            "path": "/api/commands/editor.action.selectHighlights"
        }
    ]
}
```

## Other responses:

| Code | Description |
| ---- | --------- |
| `404` | User has no right to list commands.  |
