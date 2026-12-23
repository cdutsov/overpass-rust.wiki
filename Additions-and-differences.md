overpass-rust gives the same answers as Overpass API 0.7.62, with the differences described on this page. The [changelog](https://github.com/cdutsov/overpass-rust/blob/main/CHANGELOG.md) lists the changes in each release.

- [Added in overpass-rust](#added-in-overpass-rust)
- [Not available](#not-available)
- [Different answers](#different-answers)
- [Different errors and limits](#different-errors-and-limits)

## Added in overpass-rust

| Syntax | What it does | Since |
|---|---|---|
| [`[key=a\|b]`](Tag-filters#lists-of-values) | Matches any of the listed values | 0.4.0 |
| [`[key!=a\|b]`](Tag-filters#lists-of-values) | Matches none of the listed values | 0.4.0 |
| [`[!~"regex"]`](Tag-filters#no-key-matches) | No key matches the regular expression | 0.4.0 |
| [`[out:pbf]`](Output-formats#pbf) | The answer as an OSM PBF file | 0.4.0 |

Overpass API rejects each of these with a parse error. To run a query on both implementations, use the compatible syntax below.

| overpass-rust | Works on both |
|---|---|
| `node[place=city\|town\|village]` | `node[place~"^(city\|town\|village)$"]` |
| `way[highway][highway!=footway\|steps]` | `way[highway][highway!=footway][highway!=steps]` |
| `node[amenity=recycling][!~"^recycling:"]` | `(node[amenity=recycling]; - node[amenity=recycling][~"^recycling:"~"."];)` |
| `[out:pbf]` | `[out:xml]`, then `osmium cat answer.osm -o answer.osm.pbf` |

The third replacement behaves differently for a key with an empty value, because `~"."` does not match an empty value.

## Not available

| Feature | Alternative |
|---|---|
| `[out:custom]`, `[out:popup]` | `[out:json]` or `[out:csv(...)]`, and format the answer in your program |
| The statement `local` | `out geom`, or `convert` with `::geom=geom()` |
| Back-references in regular expressions (`\\1`) | |
| `make`, `convert`, `if`, `for`, `complete`, `retro`, `timeline`, `compare` and expressions in the [XML query language](XML-query-language) | Overpass QL |
| The endpoint `/api/map` | `nwr(s,w,n,e)` with [recursion](Recursion#everything-in-a-box) |
| The endpoints `/api/convert`, `/api/kill_my_queries`, `/api/augmented_diff` | For the last one, [`[adiff:]`](History#augmented-differences) |

## Different answers

**Ways and relations follow their nodes.** When a node of a way moves, is deleted or arrives after the way, overpass-rust computes the geometry of the way and any relations that contain it from the nodes that exist now. Overpass API can keep the old position in these cases. This affects `length()`, `geom()`, `out geom` and location filters. A way with a missing node does not match `around`, `poly` or a box.

**The 180th meridian and the poles.** `around` searches across the 180th meridian and finds nodes at the poles. Overpass API misses both. A box whose eastern longitude is 180° includes the ways on that edge.

**`is_in(lat,lon)`** returns the closed ways that contain the point. Overpass API can add closed ways nearby that do not contain it.

**History.** Inside `retro`, and with `is_in` at a past date, elements have the geometry and tags from that date. Overpass API can mix in current data. In a diff with `out geom(s,w,n,e)`, Overpass API can report a relation as changed when a member way leaves the box.

**Regular expressions.** Ranges with letters outside ASCII, such as `[à-ü]` and `[а-яА-Я]`, work by code point. Overpass API rejects them as invalid.

**Sets in less common combinations**

| Query | overpass-rust | Overpass API |
|---|---|---|
| `(A; - B;)` where B reads the default set | B reads the contents of the default set before the difference | B reads the result of A |
| `(._; - ._;)` | empty set | the set keeps its original contents |
| `for.a (...)` when set `a` was never written | does not loop | loops over the default set |
| a function summarizing the loop set in the grouping expression of `for`, such as `for (count(nodes))` | counts the elements in the set | counts 0 |
| `complete` directly inside a union | starts from the input set | starts from an empty set |
| `area(<)`, `area(<<)` | closed ways only | also the relations found by the recursion |

**Generator.** The header of an answer says `Overpass API via overpass-rust v.0.4.0`, with the version of the server.

## Different errors and limits

| Query | overpass-rust | Overpass API |
|---|---|---|
| `.a.count(nodes)` in an expression | an error showing the correct form, `a.count(nodes)` | counts 0, regardless of the contents of `a` |
| Arithmetic in a bounding box, such as `(47-0.1,...)` | an error | uses the first number |
| A number without a leading digit, `.5` | an error | interpreted differently depending on where it appears |
| A `poly` string with tabs, line breaks or double spaces | works | an error |
| Expressions with more than 1024 nested operators | an error | |
| CSV with more than 10,000 columns | an error | |
| Regular expressions that take more than 5 s to compile | an error | |
