| Endpoint | Answers |
|---|---|
| `/api/interpreter` | The result of a query |
| `/api/status` | Available query slots and the timestamp of the data, as text |
| `/api/timestamp` | The timestamp of the data, as text |

The examples use a server running on your own machine at `http://localhost:8080/api/interpreter`. A hosted service can use different paths and require an API key.

## Send a query

The usual method is to send the query in a form field of a POST request. This also works for long queries, up to the [limit of the server](Errors-and-limits#limits).

```sh
curl http://localhost:8080/api/interpreter --data-urlencode 'data=[out:json];node(1);out;'
```

The query can also be sent as the entire body of a POST request.

```sh
curl http://localhost:8080/api/interpreter --data-binary @query.overpassql
```

For short queries, you can use GET.

```sh
curl -G http://localhost:8080/api/interpreter --data-urlencode 'data=[out:json];node(1);out;'
```

If you send a query as a URL parameter or form field, URL-encode characters such as `+`, `&` and `%`. HTTP libraries do this for form fields.

## Parameters

| Parameter | What it does |
|---|---|
| `data` | The query, in Overpass QL or [XML](XML-query-language) |
| `bbox` | A bounding box as `west,south,east,north`. It supplies the coordinates for `[bbox]` and `(bbox)` in the query |
| `jsonp` | The name of the function used to wrap the JSON answer |

The HTTP parameter `bbox` uses longitude first, as map libraries do. The query must use `[bbox]` or `(bbox)` to refer to it.

```sh
curl -G http://localhost:8080/api/interpreter \
  --data-urlencode 'data=[out:json][bbox];node[amenity=cafe];out;' \
  -d 'bbox=9.50,47.13,9.53,47.15'
```

Web pages on other domains may call the server from the browser. The server sends CORS headers allowing every origin in response to requests with an `Origin` header.

## Status codes

| Code | Meaning |
|---|---|
| 200 | The query ran, but may have [stopped early](#errors-while-the-query-runs) |
| 400 | There is an error in the query. The body is an HTML page with the error message and line number |
| 404 | Unknown path |
| 504 | The server is busy. A query slot did not become available within 15 seconds. Try again later |

Error pages use HTML regardless of the output format. A program can find the messages after `Error</strong>:`.

Status 429 or another code comes from a proxy or service in front of the server.

## Errors while the query runs

The server starts sending the answer while the query is still running. If the query runs out of time or memory, it has already sent status 200. The answer ends with a remark in formats that support it.

| Format | Where |
|---|---|
| XML | `<remark> runtime error: ... </remark>` before `</osm>` |
| JSON | `"remark": "runtime error: ..."` after `elements` |
| CSV | No remark |
| PBF | Status 400 if the server has sent nothing yet. Otherwise, the download stops early |

Always look for the remark when the format supports it. Otherwise a program can mistake a partial answer for a complete one.

## Closing the connection

When the client disconnects, the server stops the query.
