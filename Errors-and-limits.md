## Messages before the query runs

The server returns these messages with HTTP status 400 and identifies the line containing the error.

| Message | Cause |
|---|---|
| `';' expected - '...' found` | A semicolon is missing before the indicated word |
| `Unexpected end of input` | The last semicolon or a bracket is missing |
| `Unknown type "..."` | A misspelled statement or type, such as `nodes`, or two semicolons in a row |
| `An empty query is not allowed` | `node;` without a filter. Also `node[name=""];`, because a filter with an empty value is ignored |
| `expected - ':' found` | An unquoted key containing `:`. Write `["addr:street"]` |
| `']' expected - '-' found` | An unquoted value containing `-` or another sign |
| `bbox requires four arguments` | A list of ids without `id:`. Write `(id:1,2)` |
| `Unknown query clause` | A filter in round brackets that does not exist |
| `Put quotation marks around "..."` | Text in an expression without quotes. Write `t["name"]` |
| `Function "..." not known` | A function that does not exist |
| `... must be called in a context where it can evaluate an element` | An individual element expression such as `t["..."]` or `id()` in `make` or `if`. Put it inside `set(...)`, `sum(...)` or `u(...)` |
| `Write a.count(...) instead of .a.count(...)` | A leading dot before a set name in an expression |
| `A recursion of type 'w' produces nodes.` | A recursion filter used with the wrong [element type](Recursion#filters), as in `way(w)` |
| `Unknown output format: ...` | An output format the server does not support |
| `The selected output format does not support ...` | An unsupported option such as `out geom` with [PBF](Output-formats#pbf), or [`[diff:]`](History#differences) with a format other than XML |
| `Invalid regular expression: "..."` | A mistake in the expression, or a back-reference |
| `must be empty or contain a timestamp exactly in the form ...` | A date without the time. Write `"2026-01-15T00:00:00Z"` |

If a value list such as `[place=city|town]` gives `']' expected - '|' found`, the server is running Overpass API or a version of overpass-rust before 0.4.0. See [Additions](Additions-and-differences#added-in-overpass-rust).

## Messages while the query runs

These messages appear in the [remark](HTTP-API#errors-while-the-query-runs) of an answer with HTTP status 200.

| Message | What to do |
|---|---|
| `Query timed out in "..." at line ... after ... seconds.` | Raise [`[timeout:]`](Settings#timeout), or make the query [faster](Fast-queries) |
| `Query ran out of memory in "..." at line ...` | Raise [`[maxsize:]`](Settings#maxsize), or ask for a smaller region |
| `Filters too weak in query statement` | Add a location or tag filter. See [Filters too weak](Query-statement#filters-too-weak) |
| `Tried to use museum file but no museum files available on this instance.` | The server does not have [history](History) |
| `A print statement cannot be executed in a loop in a diff setting.` | Move `out` out of the loop, or use [`[date:]`](Settings#date-diff-adiff) twice |

The elements before the remark are correct. After a timeout or a memory error, others are missing.

## An empty answer without a message

- The server did not find the area. Check with `area[name="..."]; out;`.
- A set name is misspelled. A set that was never written is empty.
- The box has longitude first. Overpass QL expects south, west, north, east.
- `out` comes after a `foreach` or `for`. The set that held each element or group is then empty.
- `node(>)` after a query for ways. Use `node(w)`.

## Limits

| Limit | Value |
|---|---|
| Run time | `[timeout:]`, 180 s by default. Upper limit 1800 s |
| Memory | `[maxsize:]`, 512 MiB by default. Upper limit 4 GiB |
| Length of a query | 1 MiB |
| Concurrent queries | twice the number of processor threads |
| Nested statements | 1023 levels. A union counts as two |
| Nested operators in an expression | 1024 |
| Columns in CSV | 10,000 |
| Time to compile the regular expressions | 5 s |
| Iterations of `complete` | 4096 by default, 1048576 at most |

The first four are defaults that the owner of a server can [change](Running-a-server#serve).
