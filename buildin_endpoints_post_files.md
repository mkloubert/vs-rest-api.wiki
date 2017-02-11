[[Home]] >> [[Build-in endpoints|Home#build-in-endpoints-]] >> [POST] /api/files

# [POST] /api/files

Searches for files inside the workspace.

## Example

Request:

```http
POST /api/files

{
    "include": "**",
    "exclude": "*.log" 
}
```

s. [FindFilesOptions](https://mkloubert.github.io/vs-rest-api/interfaces/_api_files_.findfilesoptions.html) for more information.

Possible response:

```http
Content-type: application/json; charset=utf-8
Content-encoding: gzip
X-Vscode-Restapi: 1.0.0
Date: Sat, 11 Feb 2017 00:44:20 GMT
Connection: keep-alive
Transfer-Encoding: chunked

{
    "code": 0,
    "data": [
        {
            "creationTime": "2017-01-31T21:18:15.746Z",
            "lastChangeTime": "2017-01-31T21:18:15.747Z",
            "lastModifiedTime": "2017-01-31T21:18:15.747Z",
            "mime": "text/html",
            "name": "test.html",
            "path": "/api/workspace/test.html",
            "size": 1979,
            "type": "file",
            "openPath": "/api/editor/test.html"
        },
        {
            "creationTime": "2017-01-31T21:17:56.789Z",
            "lastChangeTime": "2017-01-31T21:17:56.790Z",
            "lastModifiedTime": "2017-01-31T21:17:56.790Z",
            "mime": "application/zip",
            "name": "test.zip",
            "path": "/api/workspace/test.zip",
            "size": 552,
            "type": "file",
            "openPath": "/api/editor/test.zip"
        }
    ]
}
```
