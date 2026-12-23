`make` and `convert` create new elements within a query, for example to hold sums, statistics or modified tags. These derived elements have a type name of your choice, tags, and optional geometry.

| Statement | Creates |
|---|---|
| [`make`](#make) | one element from a whole set |
| [`convert`](#convert) | one element for each element of a set |
| [`out count`](Output#count) | one element with the number of elements in a set |

## make

```overpassql
[out:json];
way[highway=cycleway](47.05,9.47,47.27,9.64);
make stat ways=count(ways), metres=sum(length());
out;
```

The answer has one element of type `stat`.

```json
{
  "type": "stat",
  "id": 1,
  "tags": {
    "ways": "...",
    "metres": "..."
  }
}
```

Each value is an [expression](Expressions). `make` works with whole sets, so an expression such as `t["name"]` referring to a single element causes an error here. Use a function that summarizes a set, such as `u(t["name"])`, `set(...)`, `sum(...)` or `count(...)`. To read another set, put its name before the function as in `a.count(ways)`.

## convert

```overpassql
[out:json];
nwr[amenity=restaurant](47.13,9.50,47.15,9.53);
convert restaurant
  ::id = id(),
  ::geom = center(geom()),
  name = t["name"],
  osm = type() + "/" + id();
out geom;
```

This creates one element per restaurant, with a point as its geometry even for restaurants mapped as building outlines.

`.a convert row ...->.b;` reads from `a` and writes to `b`.

## Properties

Both statements take a comma-separated list of properties.

| Property | Sets |
|---|---|
| `key = expression` | A tag. Put the key in quotes if it contains characters other than letters, digits and `_` |
| `::id = expression` | The id. If omitted, ids count up from 1 |
| `::geom = geometry` | The [geometry](Expressions#geometry) |
| `:: = ::` | All tags of the element, in `convert` only |
| `:: = expression` | The value for each key, evaluated using the expression. Within the expression, `::` stands for the value of that key |
| `a:: = expression` | One tag for each key that occurs in the set `a` |
| `!key` | Excludes this key from the generated tags |

Copy all tags except `source` and add a new tag.

```overpassql
[out:json];
node[amenity=cafe](47.13,9.50,47.15,9.53);
convert node ::id = id(), ::geom = geom(), :: = ::, !source, checked = "no";
out geom;
```

Collect the values in the set for each tag key.

```overpassql
[out:json];
node[amenity=cafe](47.13,9.50,47.15,9.53);
make all _:: = set(::);
out;
```

## Printing them

`out` prints the type, id and tags. `out geom` also prints the geometry (as GeoJSON in JSON). `out center` prints geometry as a point.

In CSV, tags can be selected as columns.

```overpassql
[out:csv(name, metres)];
way[highway][name](47.140,9.520,47.142,9.523);
for (t["name"]) {
  make street name=_.val, metres=sum(length());
  out;
}
```

Sets can hold derived elements like any other elements. Use `derived[key=value]` to filter them, for example `derived._[name]`. A PBF file cannot hold them.
