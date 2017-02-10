[[Home]] >> [[Build-in endpoints|Home#build-in-endpoints-]] >> [GET] /api/outputs

# [GET] /api/outputs

Gets all output channels handled by the extension.

## Example

Request:

```http
GET /api/outputs
```

Possible response:

```http
Content-type: application/json; charset=utf-8
X-Vscode-Restapi: 1.0.0
Date: Fri, 10 Feb 2017 17:50:28 GMT
Connection: keep-alive
Transfer-Encoding: chunked

{
    "code": 0,
    "data": [
        {
            "name": "REST API"
        },
        {
            "name": "My output channel",
            "id": 0,
            "path": "/api/outputs/0"
        }
    ]
}
```
