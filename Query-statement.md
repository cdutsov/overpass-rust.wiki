A query statement finds elements of a given type that match its filters.

```
type filter filter ... ->.set;
```

```overpassql
[out:json];
nwr[amenity=restaurant][cuisine](47.13,9.50,47.15,9.53)->.found;
.found out center;
```

An element is in the result when it passes every filter. The order of the filters does not change the result.

## Types

| Type | Finds |
|---|---|
| `node` | Nodes |
| `way` | Ways |
| `rel`, `relation` | Relations |
| `nwr` | Nodes, ways and relations |
| `nw`, `nr`, `wr` | Nodes and ways, nodes and relations, or ways and relations, respectively |
| `area` | [Areas](Areas) and closed ways |
| `derived` | [Derived elements](Derived-elements), from a set |

## Filters

| Filter | Keeps elements | Page |
|---|---|---|
| `[key]` `[key=value]` `[key~"regex"]` ... | with matching tags | [Tag filters](Tag-filters) |
| `(south,west,north,east)` | in a box | [Location filters](Location-filters#box) |
| `(around:radius,lat,lon)` | near a point, a line or a set | [Location filters](Location-filters#around) |
| `(poly:"lat lon ...")` | in a polygon | [Location filters](Location-filters#polygon) |
| `(area)` `(area.a)` `(area:id)` | in an area | [Areas](Areas) |
| `(id)` `(id:1,2,3)` | with these ids | [below](#by-id) |
| `.a` | in the set `a` | [below](#from-a-set) |
| `(w)` `(r)` `(bn)` `(>)` ... | connected to elements in a set | [Recursion](Recursion) |
| `(pivot)` | from which an area was made | [Areas](Areas#from-an-area-to-its-element) |
| `(newer:"t")` | changed since a date | [below](#by-date-and-user) |
| `(changed:"t1","t2")` | changed between two dates | [History](History#changed) |
| `(user:"name")` `(uid:1)` | last changed by a user | [below](#by-date-and-user) |
| `(user_touched:"name")` `(uid_touched:1)` | ever changed by a user | [History](History#by-user) |
| `(if:expression)` | for which an expression is true | [below](#by-expression) |

A query needs at least one filter, unless there is a [global box](Settings#bbox).

## By id

```overpassql
[out:json];
node(4759902921);
out;
way(id:6065796,243055679);
out geom;
```

A single id can stand alone. For several ids, include `id:` because the server reads `(1,2)` as a box with two numbers missing. It skips any ids that do not exist without returning an error.

## From a set

`node.a` starts from the nodes in the set `a`. Listing several sets gives only the elements that occur in all of them.

```overpassql
[out:json];
area[name="Vaduz"][admin_level=8]->.town;
nwr[amenity=restaurant](area.town)->.food;
nwr[wheelchair=yes](area.town)->.access;
nwr.food.access;
out center;
```

`node._` starts from the default set.

## By date and user

```overpassql
[out:json];
node[amenity](47.05,9.47,47.27,9.64)(newer:"2025-06-01T00:00:00Z");
out meta;
```

`(newer:"...")` keeps elements whose current version is from that time or later. `(user:"name")` and `(uid:123)` keep elements whose current version was saved by the specified mapper. Both accept several values, as in `(user:"Anna","Ben")` and `(uid:1,2,3)`. User names must match exactly, including case.

These filters read the metadata of each element, so the server has to store it. With data that lacks user names, such as public Geofabrik extracts, the `user` filter returns an empty result.

## By expression

`(if:...)` evaluates an [expression](Expressions) for each element and keeps those for which it is true.

```overpassql
[out:json];
way[highway=residential](47.13,9.50,47.15,9.53)(if: length() > 300);
out geom;
```

It is the slowest kind of filter because the server evaluates the expression for every element that passes the other filters. Use tag and location filters to keep that number small.

## Filters too weak

Some filters, such as `(newer:...)`, `(if:...)` and `[key!=value]`, do not narrow down where the server needs to look. A query using only these filters reads every node or way on the server and returns this remark.

```
runtime error: Filters too weak in query statement: specify in addition a bbox, a tag filter, or similar.
```

The elements in the answer are correct. To make the query faster, add a location filter or a filter for a tag the elements have. `[!key]` alone is just as slow and does not give a remark.
