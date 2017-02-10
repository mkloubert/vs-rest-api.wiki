[[Home]] >> [[Build-in endpoints|Home#build-in-endpoints-]] >> [GET] /api/appglobals

# [GET] /api/appglobals

Returns all values.

## Example

Request:

```http
GET /api/appglobals
```

Possible response:

```http
Content-type: application/json; charset=utf-8
Content-encoding: gzip
X-Vscode-Restapi: 1.0.0
Date: Fri, 10 Feb 2017 15:06:36 GMT
Connection: keep-alive
Transfer-Encoding: chunked

{
    "code": 0,
    "data": {
        "TM": 59.79,
        "MK": "23979"
    }
}
```
