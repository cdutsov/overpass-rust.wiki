Overpass API also supports an older query syntax using XML elements. overpass-rust can run queries in this syntax. Only Overpass QL receives new language features, so use Overpass QL for new queries.

A query that starts with `<` is interpreted as XML.

```xml
<osm-script output="json" timeout="25">
  <query type="node">
    <has-kv k="amenity" v="cafe"/>
    <bbox-query s="47.13" w="9.50" n="47.15" e="9.53"/>
  </query>
  <print/>
</osm-script>
```

Here is the same query in Overpass QL.

```overpassql
[out:json][timeout:25];
node[amenity=cafe](47.13,9.50,47.15,9.53);
out;
```

## Settings

Settings are attributes of `<osm-script>`.

| Attribute | Overpass QL |
|---|---|
| `output="json"` | `[out:json]`. Also `xml`, `csv`, `pbf` |
| `output-config="::id,name"` | the contents of the parentheses in `[out:csv(...)]` |
| `timeout="60"` | `[timeout:60]` |
| `element-limit="1073741824"` | `[maxsize:1073741824]` |
| `bbox="s,w,n,e"` | `[bbox:s,w,n,e]` |
| `date="..."` | `[date:"..."]` |
| `from="..." date="..."` | `[diff:"...","..."]` |
| `from="..." date="..." augmented="deletions"` | `[adiff:"...","..."]` |

## Statements

| XML | Overpass QL |
|---|---|
| `<query type="node">...</query>` | `node...;` |
| `<union>...</union>` | `(...);` |
| `<difference>...</difference>` | `(... - ...);` |
| `<item set="a"/>` in a union or difference | `.a;` |
| `<recurse type="down"/>` | `>;` |
| `<recurse type="down-rel"/>` | `>>;` |
| `<recurse type="up"/>` | `<;` |
| `<recurse type="up-rel"/>` | `<<;` |
| `<foreach>...</foreach>` | `foreach {...}` |
| `<coord-query lat="..." lon="..."/>` | `is_in(lat,lon);` |
| `<map-to-area/>` | `map_to_area;` |
| `<print/>` | `out;` |

Use the attributes `from` and `into` to specify the input and output sets. `<query type="node" into="a">` corresponds to `node...->.a;`, and `<recurse from="a" type="down"/>` to `.a >;`.

`<print>` accepts the following attributes.

| Attribute | Values | Overpass QL |
|---|---|---|
| `mode` | `ids_only` `skeleton` `body` `tags` `meta` `count` | `ids` `skel` `body` `tags` `meta` `count` |
| `geometry` | `skeleton` `full` `bounds` `center` | none, `geom`, `bb`, `center` |
| `order` | `id` `quadtile` | `asc`, `qt` |
| `limit` | a number | the number |

## Filters

Filters go inside `<query>`.

| XML | Overpass QL |
|---|---|
| `<has-kv k="name"/>` | `[name]` |
| `<has-kv k="name" v="Vaduz"/>` | `[name=Vaduz]` |
| `<has-kv k="name" modv="not" v="Vaduz"/>` | `[name!=Vaduz]` |
| `<has-kv k="name" regv="^V"/>` | `[name~"^V"]` |
| `<has-kv k="name" regv="^v" case="ignore"/>` | `[name~"^v",i]` |
| `<has-kv regk="^addr:" regv="."/>` | `[~"^addr:"~"."]` |
| `<bbox-query s="" w="" n="" e=""/>` | `(s,w,n,e)` |
| `<around radius="100" lat="" lon=""/>` | `(around:100,lat,lon)` |
| `<around from="a" radius="100"/>` | `(around.a:100)` |
| `<polygon-query bounds="lat lon ..."/>` | `(poly:"lat lon ...")` |
| `<area-query from="a"/>`, `<area-query ref="3601155956"/>` | `(area.a)`, `(area:3601155956)` |
| `<id-query type="node" ref="1"/>` | `(1)` |
| `<item set="a"/>` | `node.a` |
| `<recurse type="way-node"/>` | `(w)` |
| `<recurse type="relation-node" role="stop"/>` | `(r:"stop")` |
| `<recurse type="node-way"/>` | `(bn)` |
| `<newer than="..."/>` | `(newer:"...")` |
| `<user name="..."/>`, `<user uid="1"/>` | `(user:"...")`, `(uid:1)` |
| `<pivot/>` | `(pivot)` |

## Overpass QL only

The following features are unavailable in the XML syntax of overpass-rust.

`make`, `convert`, `for`, `if`, `complete`, `(if:)` and all [expressions](Expressions), `changed`, `timeline`, `retro`, `compare`, [lists of values](Tag-filters#lists-of-values) and [`[!~"regex"]`](Tag-filters#no-key-matches).

In XML, `v="a|b"` is one value.
