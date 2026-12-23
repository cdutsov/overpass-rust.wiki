Ways refer to their nodes, and relations refer to their members. Recursion follows these references to find the members of elements or the elements that contain them.

There are two forms. A **statement** such as `>;` takes a set and returns the connected elements it finds. A **filter** such as `(w)` goes inside a query statement and can be combined with other filters.

## Statements

| Statement | Returns |
|---|---|
| `>` | Nodes of ways in the input set, and member nodes, member ways and nodes of those member ways for relations in the input set |
| `>>` | The same, also following relations inside relations. The relations themselves are in the result |
| `<` | Ways that contain the nodes, relations that contain the nodes or ways, and relations in the input set |
| `<<` | The same, plus relations that contain those relations at every level |

The statements read the default set unless you specify another one. For example, `.a > ->.b;` reads set `a` and writes the result to `b`.

`>` does not return the ways it started from. To keep them, use a [union](Sets#union).

```overpassql
[out:xml];
way[highway][name="Städtle"](47.13,9.50,47.15,9.53);
(._; >;);
out;
```

This is the usual form for programs that need separate nodes, ways and relations as in an OSM file. For a map, [`out geom`](Output#geometry) is shorter.

## Filters

| Filter | Element type | Keeps |
|---|---|---|
| `(w)` | `node` | nodes of the ways in the set |
| `(w:1)`, `(w:-1)`, `(w:1,-1)` | `node` | first node, last node, or both ends of each way in the set |
| `(r)` | `node` `way` `rel` | members of the relations in the set |
| `(r:"role")` | `node` `way` `rel` | members with this role |
| `(bn)` | `way` `rel` | elements that contain a node of the set |
| `(bn:1)`, `(bn:-1)` | `way` | ways that start, end at a node of the set |
| `(bw)` | `rel` | relations that contain a way of the set |
| `(br)` | `rel` | relations that contain a relation of the set |
| `(bn:"role")`, `(bw:"role")`, `(br:"role")` | `rel` | relations containing a member of the specified type with this role |
| `(way_cnt:2-)` | `node` | nodes in two or more ways of the set |
| `(way_link:3-)` | `node` | nodes where three or more way segments of the set meet |
| `(>)` `(>>)` `(<)` `(<<)` | any | what the statement returns, with [exceptions](#the-arrows-as-filters) |

`w` and `r` stand for "from the ways" and "from the relations". `bn`, `bw` and `br` stand for "backwards from nodes, ways, relations". Each reads the default set. `(w.a)` reads the set `a`.

Find the bus stops that belong to a bus line.

```overpassql
[out:csv(name)];
rel[route=bus](47.13,9.50,47.15,9.53);
node(r)[highway=bus_stop];
out;
```

`(r:"")` finds members with an empty role. The filter accepts a single role. For two roles, use a union.

Relations can be members of other relations. The bus route relations of a line belong to a `route_master` relation.

```overpassql
[out:csv(::id, name)];
rel[route=bus][ref=21](47.13,9.50,47.15,9.53);
rel(br)[type=route_master];
out;
```

## Crossings

`way_cnt` counts the ways a node belongs to. `(way_cnt:2)` means two, `(way_cnt:2-)` two or more, `(way_cnt:2-4)` two to four. The following query finds where two streets meet.

```overpassql
[out:json][bbox:47.13,9.50,47.15,9.53];
way[highway][name="Städtle"]->.a;
way[highway][name="Rathausgasse"]->.b;
node(w.a)(w.b);
out;
```

`way_link` counts the segments that meet at the node. A road split into two ways has two links at the split. A junction with three arms has three.

```overpassql
[out:json];
way[highway=primary](47.13,9.51,47.15,9.53);
node(way_link:3-);
out;
```

## Everything in a box

Get the same data as the "Export" button on openstreetmap.org, including all nodes of the ways and the relations they belong to.

```overpassql
[out:xml];
(
  node(47.140,9.520,47.142,9.523);
  <;
);
(._; >;);
out meta;
```

This query also includes ways that cross the box without a node inside.

```overpassql
[out:xml];
nwr(47.140,9.520,47.142,9.523);
(._; >;);
out meta;
```

## Follow connected ways

[`complete`](Loops-and-conditions#complete) repeats a recursion until nothing new is found.

## The arrows as filters

In parentheses, the arrows can be combined with other filters, as in `node(>)[highway=crossing];`. They differ from the statements in two ways.

- `node(>)` and `node(>>)` look at relations only. For the nodes of ways, use `node(w)`.
- `rel(<)` does not include the relations of the input.

These filters read the default set. `(<.a)` ignores the set name `a`.
