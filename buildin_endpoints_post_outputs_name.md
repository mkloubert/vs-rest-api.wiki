[[Home]] >> [[Build-in endpoints|Home#build-in-endpoints-]] >> [POST] /api/outputs/{name}

# [POST] /api/outputs/{name}

Creates a new output channel.

## Example

Request:

```http
POST /api/outputs/My%20output%20channel
```

Possible response:

```http
Content-type: application/json; charset=utf-8
X-Vscode-Restapi: 1.0.0
Date: Fri, 10 Feb 2017 17:57:59 GMT
Connection: keep-alive
Transfer-Encoding: chunked

{
    "code": 0,
    "data": {
        "name": "My output channel",
        "id": 0,
        "path": "/api/outputs/0"
    }
}
```
