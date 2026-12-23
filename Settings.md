Settings go at the start of the query, each in square brackets, with one semicolon after the last.

```overpassql
[out:json][timeout:60][maxsize:256Mi][bbox:47.05,9.47,47.27,9.64];
node[tourism=viewpoint];
out;
```

If you specify a setting twice, the last value takes effect.

| Setting | Default | What it does |
|---|---|---|
| [`[out:format]`](#out) | `xml` | Format of the answer |
| [`[timeout:n]`](#timeout) | `180` | Maximum run time (seconds) |
| [`[maxsize:n]`](#maxsize) | `512Mi` | Maximum memory in bytes |
| [`[bbox:s,w,n,e]`](#bbox) | the whole world | Bounding box for query statements |
| [`[date:"t"]`](#date-diff-adiff) | now | Data as it was at a past date |
| [`[diff:"t1","t2"]`](#date-diff-adiff) | | Changes between two dates |
| [`[adiff:"t1","t2"]`](#date-diff-adiff) | | The same, with information about elements that left the result |

## out

| Value | Answer |
|---|---|
| `[out:xml]` | OSM XML |
| `[out:json]` | JSON |
| `[out:csv(fields; header; separator)]` | A table |
| `[out:pbf]` | OSM PBF file. overpass-rust only, since 0.4.0 |

[Output formats](Output-formats) describes each format. The setting `[out:...]` chooses the format, and the statement [`out`](Output) prints the result.

## timeout

`[timeout:60]` stops the query after a minute. The answer keeps the results already printed and ends with a [remark](Errors-and-limits#messages-while-the-query-runs).

The server caps this value at 1800 seconds unless its owner has changed that limit. Give your HTTP client a longer timeout than the query.

## maxsize

`[maxsize:1Gi]` lets the query use 1 GiB of memory. Specify either a number of bytes or a number with one of these suffixes.

| Ending | Factor |
|---|---|
| `ki`, `Mi`, `Gi` | 1024, 1024², 1024³ |
| `k`, `M`, `G` | 1000, 1000², 1000³ |

The suffixes work for `timeout` too. A query that needs more memory stops with the remark `Query ran out of memory`. The server limit is 4 GiB unless its owner has changed it. Some servers reserve this memory before the query starts, so a large value can mean a longer wait.

## bbox

`[bbox:south,west,north,east]` limits query statements to a box, with the exceptions below.

```overpassql
[out:json][bbox:47.13,9.50,47.15,9.53];
(
  node[amenity=cafe];
  way[amenity=cafe];
);
out center;
```

With a global box, a query statement can omit all other filters, as in `[bbox:47.140,9.520,47.142,9.523];node;out;`.

The global box does not apply to statements that already specify which elements to find.

- a query statement with only one filter in parentheses, such as `node(1)`, `node(around:50,47.14,9.52)` or `node(w)`
- the recursion statements `>`, `>>`, `<`, `<<`

So `way[highway]; >; out;` returns all nodes of the ways, including those outside the box.

A program can send the box as the [`bbox` parameter](HTTP-API#parameters) and use `[bbox]` or `(bbox)` in the query. These placeholders cause an error if the parameter is missing.

## date, diff, adiff

These settings need a server with history. See [History](History) for details and examples.

```overpassql
[out:json][date:"2026-01-15T00:00:00Z"];
area[name="Vaduz"][admin_level=8];
node[amenity=cafe](area);
out meta;
```

`[diff:]` and `[adiff:]` work with `[out:xml]` only. If you omit the second date, the server uses the current time.
