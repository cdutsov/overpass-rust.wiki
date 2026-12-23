**New** marks syntax supported only by overpass-rust since 0.4.0.

## Settings

| | |
|---|---|
| `[out:xml]` `[out:json]` `[out:csv(::id, name)]` | Format |
| `[out:pbf]` | Format. **New** |
| `[timeout:60]` `[maxsize:1Gi]` | Limits |
| `[bbox:south,west,north,east]` | Bounding box for query statements, with [exceptions](Settings#bbox) |
| `[date:"2026-01-15T00:00:00Z"]` | Data as it was at a date |
| `[diff:"t1","t2"]` `[adiff:"t1","t2"]` | Differences |

Use one semicolon after the last setting. See [Settings](Settings), [Output formats](Output-formats) and [History](History).

## Find

`node` `way` `rel` `nwr` `nw` `nr` `wr` `area` `derived`

| Tags | |
|---|---|
| `[key]` `[!key]` | Key present, key absent |
| `[key=value]` `[key!=value]` | Equal, not equal |
| `[key=a\|b]` `[key!=a\|b]` | One of the values, none of the values. **New** |
| `[key~"regex"]` `[key!~"regex"]` `[key~"regex",i]` | Matches, does not match, without regard to case |
| `[~"key"~"value"]` | A tag whose key and value match |
| `[!~"key"]` | No key matches. **New** |

| Place | |
|---|---|
| `(south,west,north,east)` | Box |
| `(around:100,lat,lon)` `(around.a:100)` | Distance in metres from a point, or from elements in a set |
| `(poly:"lat lon lat lon lat lon")` | Polygon |
| `(area)` `(area.a)` `(area:3601155956)` | Area |

| Connected to a set | |
|---|---|
| `node(w)` `node(w:1,-1)` | Nodes of ways, ends of ways |
| `node(r)` `way(r:"role")` | Members of relations |
| `way(bn)` `rel(bn)` `rel(bw)` `rel(br)` | Ways or relations containing nodes, ways or relations |
| `node(way_cnt:2-)` `node(way_link:3-)` | In several ways, where segments meet |
| `rel(pivot)` | The relation of an area |

| Other | |
|---|---|
| `(1)` `(id:1,2,3)` | Ids |
| `node.a.b` | In both sets |
| `(newer:"t")` `(changed:"t1","t2")` | By date |
| `(user:"name")` `(uid:1)` `(user_touched:"name")` `(uid_touched:1)` | By mapper |
| `(if: length() > 100)` | By expression |

See [Query statement](Query-statement), [Tag filters](Tag-filters), [Location filters](Location-filters), [Areas](Areas) and [Recursion](Recursion).

## Other statements

| | |
|---|---|
| `>;` `>>;` `<;` `<<;` | Down to members, up to elements that contain them |
| `is_in;` `is_in(lat,lon);` | Areas containing a point |
| `map_to_area;` | Convert relations to their areas |
| `(a; b;);` `(a; - b;);` | Union, difference |
| `.a;` `.a->.b;` | Copy a set |
| `foreach {...}` `for (expression) {...}` | Loop over elements, or over groups with the same value |
| `if (expression) {...} else {...}` | Condition |
| `complete {...}` | Repeat until nothing is new |
| `make type key=expression;` | One element from a set |
| `convert type key=expression;` | One element for each input element |
| `timeline(node, 1);` `retro ("t") {...}` `compare (delta: expression);` | History |

`->.a` at the end writes to the set `a`. `.a` in front reads from it.

## Print

`out` accepts the following options in any order.

| | |
|---|---|
| `ids` `skel` `body` `tags` `meta` `count` | Detail |
| `geom` `bb` `center` `geom(s,w,n,e)` | Geometry |
| `asc` `qt` | Order |
| `10` | Limit |
| `noids` | Without ids |

See [Output](Output).

## Expressions

| | |
|---|---|
| Operators | `? :` `\|\|` `&&` `==` `!=` `<` `<=` `>` `>=` `+` `-` `*` `/` `!` |
| Element | `t["key"]` `is_tag("key")` `keys()` `id()` `type()` `is_closed()` `length()` `lat()` `lon()` |
| Metadata | `version()` `timestamp()` `changeset()` `user()` `uid()` |
| Counts | `count_tags()` `count_members()` `count_distinct_members()` `count_by_role("r")` `count_distinct_by_role("r")` |
| Members | `per_member(...)` `per_vertex(...)` with `pos()` `mtype()` `ref()` `role()` `angle()` |
| Sets | `count(nodes)` `u(...)` `set(...)` `min(...)` `max(...)` `sum(...)` `a.count(ways)` `_.val` |
| Text | `number(x)` `is_number(x)` `suffix(x)` `abs(x)` `date(x)` `is_date(x)` |
| Lists | `lrs_in(x, l)` `lrs_isect(a, b)` `lrs_union(a, b)` `lrs_min(l)` `lrs_max(l)` |
| Geometry | `geom()` `center(g)` `hull(g)` `trace(g)` `gcat(g)` `pt(lat, lon)` `lstr(...)` `poly(...)` |

See [Expressions](Expressions).
