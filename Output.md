`out` prints the contents of a set. A query can have several `out` statements, and the answer includes the elements in the order in which they are printed.

```
.set out options;
```

```overpassql
[out:json];
node[amenity=cafe](47.13,9.50,47.15,9.53);
out body qt 10;
```

The options can appear in any order. The statement chooses what to print, and the setting [`[out:json]`](Output-formats) chooses the format.

## Detail

| Option | Prints |
|---|---|
| `ids` | Type and id |
| `skel` | Type and id, plus coordinates of nodes, node ids of ways and members of relations |
| `body` | Everything from `skel`, plus tags. This is the default |
| `meta` | Everything from `body`, plus version, timestamp, changeset and user |
| `tags` | Type, id and tags, without coordinates, node ids and members |
| `count` | The number of elements only, see [below](#count) |

## Geometry

| Option | Adds |
|---|---|
| `geom` | The coordinates of every node of a way and every member of a relation, plus the bounding box of each way or relation |
| `bb` | The bounding box of each way or relation |
| `center` | The centre of that bounding box, as a single point |

```overpassql
[out:json];
way[highway=footway](47.140,9.520,47.142,9.523);
out tags geom;
```

The centre can lie outside the element, for example if a building is L-shaped.

Geometry and detail options can be combined, as in `out ids geom;` or `out tags center;`. For nodes, all three geometry options add the coordinates.

To print the nodes of ways as separate elements, use `(._; >;); out;`. Programs that read OSM files need that form.

### Geometry in a box

`out geom(south,west,north,east)` prints only coordinates in or near the specified box. This trims the geometry of a long river to the part visible on a map.

```overpassql
[out:json];
way[waterway=river][name="Rhein"](47.13,9.49,47.15,9.53);
out geom(47.13,9.49,47.15,9.53);
```

Positions outside the box appear as `null` in JSON and without coordinates in XML. A segment that crosses the edge is kept. A relation member that is completely outside has an empty list.

## Order

| Option | Order |
|---|---|
| `asc` | By id. This is the default |
| `qt` | By position on the map |

Nodes come first, then ways, relations, areas and derived elements.

## Limit

A number limits how many elements are printed. For example, `out 10;` prints up to 10 elements. They are the first in the order described above, so nodes come before ways. There is no option to skip elements.

## Without ids

`noids` leaves out the ids.

## count

```overpassql
[out:json];
nwr[amenity](47.13,9.50,47.15,9.53);
out count;
```

The answer has one element of type `count`.

```json
{
  "type": "count",
  "id": 0,
  "tags": {
    "nodes": "...",
    "ways": "...",
    "relations": "...",
    "total": "..."
  }
}
```

If the query uses areas, the answer also has an `areas` count, included in the total. In CSV, the total is in the `::count` field.

```overpassql
[out:csv(::count, ::"count:nodes", ::"count:ways")];
nwr[amenity](47.13,9.50,47.15,9.53);
out count;
```

For a count together with other values, use [`make`](Derived-elements#make) with `count(...)`.
