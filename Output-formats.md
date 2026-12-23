| Setting | Format | Content type |
|---|---|---|
| `[out:xml]` | [OSM XML](#xml), the default | `application/osm3s+xml` |
| `[out:json]` | [JSON](#json) | `application/json` |
| `[out:csv(...)]` | [Table](#csv) | `text/csv` |
| `[out:pbf]` | [OSM PBF](#pbf), overpass-rust only | `application/octet-stream` |

The Overpass API formats `[out:custom]` and `[out:popup]` are unavailable.

Every format except CSV includes the source and licence of the data. If you publish the data, name OpenStreetMap and the ODbL. See [openstreetmap.org/copyright](https://www.openstreetmap.org/copyright).

## XML

```xml
<?xml version="1.0" encoding="UTF-8"?>
<osm version="0.6" generator="Overpass API via overpass-rust v.0.4.0">
<note>The data included in this document is from www.openstreetmap.org. The data is made available under ODbL.</note>
<meta osm_base="2026-01-01T21:21:30Z"/>

  <node id="1" lat="47.1413077" lon="9.5210520">
    <tag k="amenity" v="cafe"/>
  </node>

</osm>
```

`osm_base` is the timestamp of the data. In queries that use areas, the `areas` field gives the timestamp of the computed areas. JOSM and other OSM programs read this format. With `out geom`, `<nd>` and `<member>` include coordinates, which some programs do not expect.

[`[diff:]` and `[adiff:]`](History#differences) work in XML only.

## JSON

```json
{
  "version": 0.6,
  "generator": "Overpass API via overpass-rust v.0.4.0",
  "osm3s": {
    "timestamp_osm_base": "2026-01-01T21:21:30Z",
    "copyright": "The data included in this document is from www.openstreetmap.org. The data is made available under ODbL."
  },
  "elements": [
    { "type": "node", "id": 1, "lat": 47.1413077, "lon": 9.5210520, "tags": { "amenity": "cafe" } }
  ]
}
```

| Field | Applies to | Contents or output option |
|---|---|---|
| `type`, `id` | all | |
| `lat`, `lon` | nodes | |
| `nodes` | ways | list of node ids |
| `members` | relations | list of `type`, `ref`, `role` |
| `tags` | all with tags | |
| `center` | ways, relations | `lat`, `lon` with `out center` |
| `bounds` | ways, relations | `minlat`, `minlon`, `maxlat`, `maxlon` with `out geom` or `out bb` |
| `geometry` | ways | List of `lat`, `lon` pairs with `out geom` |
| `geometry` in a member | relations | `out geom` for member ways. Member nodes have `lat`, `lon` |
| `timestamp`, `version`, `changeset`, `user`, `uid` | all | `out meta` |
| `geometry` | derived elements | A GeoJSON geometry with `out geom` |
| `remark` | the whole answer | when the [query stopped early](Errors-and-limits#messages-while-the-query-runs) |

To use the JSON result as GeoJSON, convert it with [osmtogeojson](https://github.com/tyrasd/osmtogeojson), which also runs in a browser.

## CSV

```
[out:csv(field, field, ...; header; "separator")]
```

```overpassql
[out:csv(::type, ::id, ::lat, ::lon, name, "addr:street"; true; ",")];
nwr[amenity=restaurant](47.13,9.50,47.15,9.53);
out center;
```

- A **field** is a tag key or one of the special fields listed below with the prefix `::`. Keys with a `:` or other punctuation need quotes.
- **header** is `true` to include a line with column names, or `false` to omit it. The default is `true`.
- **separator** is the text to use between columns. The default is a tab.

| Field | Holds | Needs |
|---|---|---|
| `::type` | `node`, `way`, `relation` | |
| `::otype` | The type as a number (1, 2, 3) | |
| `::id` | The id | |
| `::lat`, `::lon` | The position | for ways and relations `out center`, `bb` or `geom` |
| `::version`, `::timestamp`, `::changeset`, `::user`, `::uid` | Metadata | `out meta` |
| `::count` | The total | `out count` |
| `::"count:nodes"`, `::"count:ways"`, `::"count:relations"`, `::"count:areas"` | Counts by type | `out count` |

A missing value produces an empty field. Values containing a comma, a quote or a line break are enclosed in double quotes, and any quote inside is doubled. A tab or another separator inside a value does not trigger quoting, so `","` is the safest separator.

Errors during query execution do not appear in CSV. To check for a complete result, use JSON or print `out count` in a second query.

## PBF

**overpass-rust only, since 0.4.0.** `[out:pbf]` returns an [OSM PBF](https://wiki.openstreetmap.org/wiki/PBF_Format) file, the format used for planet files and Geofabrik extracts. Programs such as osmium, GDAL and osm2pgsql read it. The download is smaller than compressed JSON or XML.

```overpassql
[out:pbf];
way[highway](47.13,9.50,47.15,9.53);
(._; >;);
out meta;
```

```sh
curl http://localhost:8080/api/interpreter -o roads.osm.pbf \
  --data-urlencode 'data=[out:pbf];way[highway](47.13,9.50,47.15,9.53);(._;>;);out meta;'
osmium fileinfo -e roads.osm.pbf
```

A PBF file holds nodes with coordinates, ways and relations. Use `out skel`, `out body` or `out meta`, any of which can be combined with a limit and `qt`.

The following options cause errors before the query runs.

| Not possible | Use |
|---|---|
| `out ids` | `out skel` |
| `out tags` | `out body` |
| `out geom`, `out bb`, `out center` | `(._; >;); out;` for the nodes of the ways |
| `out count`, `noids`, `make`, `convert` | another format |
| `[diff:]`, `[adiff:]` | `[out:xml]` |

An area or a `timeline` in the output stops the query with an error.

**Order.** osm2pgsql and some other programs require nodes first, then ways, then relations, each sorted by id. A single `out` statement without `qt` gives that order. If a query has several `out` statements, sort the file with `osmium sort`.

**Errors.** The format cannot include a remark. If the query fails before sending any output, the answer is an error page with HTTP status 400. If it fails later, the server interrupts the download, and the HTTP client reports an incomplete answer.

The file header contains the timestamp, source and licence of the data, and the bounding box from `[bbox:]`. The blocks are compressed with zlib. Passing options as `[out:pbf(...)]` causes an error.
