overpass-rust plans each query statement by starting with the filter that leaves the fewest elements to read. The order in which you write the filters does not matter. Include at least one filter that matches a small number of elements.

## Say where

A query for a tag across the whole planet reads every element with that tag. A bounding box, an area or `around` limits the search to one region. Use the smallest region that meets your needs.

## Say which value

From fast to slow:

| Filter | The server looks up |
|---|---|
| `[amenity=cafe]` | one value in the index |
| `[amenity=cafe\|bar]` | each value in the index |
| `[amenity~"^(cafe\|bar)$"]` | each value in the index, for up to about 250 alternatives |
| `[amenity]` | every element with the key |
| `[name~"bahn"]` | every value of the key |
| `[~"^addr:"~"."]` | every tag |
| `(if: ...)` | every element that passed the other filters |

`[name~"bahn"]` is fast when combined with a location filter or with `[railway=station]`. On its own, on a server with the whole planet, it reads every name in the world.

Negative filters such as `[!name]` do not narrow where the server looks. Combine them with another tag filter.

## Ask for what you use

| If you need | Print |
|---|---|
| only the number | `out count;` |
| a point on a map | `out tags center;` |
| a shape on a map | `out tags geom;` |
| a file for OSM programs | `(._; >;); out;` |
| who edited it and when | `out meta;` |

`out geom` returns the elements with geometry in one result list. `(._; >;); out;` sends every node as a separate element, making the result several times larger.

[PBF](Output-formats#pbf) is the smallest format for large answers.

## One query for many things

Do not send a query for each element of a list. Ask for all ids at once:

```overpassql
[out:json];
way(id:6065796,243055679,484270256);
out tags center;
```

You can also combine searches for several places. One query with [`around.a`](Location-filters#near-other-elements) or [`foreach`](Loops-and-conditions#foreach) can replace hundreds of small ones.

If two parts of a query need the same elements, keep them in a named set and filter that set.

```overpassql
[out:json];
nwr[amenity](47.13,9.50,47.15,9.53)->.all;
nwr.all[amenity=cafe];
out center;
nwr.all[amenity=restaurant];
out center;
```

## Large regions

- Set `[timeout:]` and `[maxsize:]` according to what the query needs. A server can delay a query with large limits until resources are available.
- To process many tags across a whole country, use a data [extract](https://download.geofabrik.de) and osmium.
- Keep the answer. Data from yesterday is recent enough for most maps.
