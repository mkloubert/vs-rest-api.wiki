[[Home]] >> [[Build-in endpoints|Home#build-in-endpoints-]] >> [GET] /api/editors

# [GET] /api/editors

Gets all opened editor tabs.

## Example

Request:

```http
GET /api/editors
```

Possible response:

```http
Content-type: application/json; charset=utf-8
Content-encoding: gzip
X-Vscode-Restapi: 1.0.0
Date: Fri, 10 Feb 2017 15:18:15 GMT
Connection: keep-alive
Transfer-Encoding: chunked

{
    "code": 0,
    "data": [
        {
            "content": "doctype html\r\nhtml(lang=\"en\")\r\n  head\r\n    title= pageTitle\r\n    script(type='text/javascript').\r\n      if (foo) bar(1 + 5)\r\n  body\r\n    h1 Pug - node template engine\r\n    #container.col\r\n      if youAreUsingPug\r\n        p You are amazing, Marcel!\r\n      else\r\n        p Get on it!\r\n      p.\r\n        Pug is a terse and simple templating language with a\r\n        strong focus on performance and powerful features.",
            "file": {
                "mime": "application/octet-stream",
                "name": "test.pug",
                "path": "/api/workspace/test.pug"
            },
            "isDirty": false,
            "isUntitled": false,
            "lang": "jade",
            "lines": 16,
            "id": 1,
            "path": "/api/editors/1"
        }
    ]
}
```
