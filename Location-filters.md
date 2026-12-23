| Filter | Keeps elements |
|---|---|
| `(south,west,north,east)` | in a [bounding box](#box) |
| `(around:radius,lat,lon)` | within a [distance](#around) of a point |
| `(around:radius,lat,lon,lat,lon,...)` | within a distance of a line |
| `(around.a:radius)` | within a distance of the elements in the set `a` |
| `(poly:"lat lon lat lon ...")` | in a [polygon](#polygon) |
| `(area)`, `(area.a)`, `(area:id)` | in an area, see [Areas](Areas) |

A query statement can have several location filters. An element must match each one.

## When is an element inside?

| Element | It is inside when |
|---|---|
| Node | the point is inside or on the edge |
| Way | any part of it is inside, including a road that crosses a box without a node inside |
| Relation | a member node or member way is inside. Members that are relations do not count |

The result includes the whole element, including any parts outside the region. To restrict the geometry to a box, use [`out geom(s,w,n,e)`](Output#geometry-in-a-box).

For ways, the filter tests the line itself. A box in the middle of a large lake does not touch the shoreline, so it does not find the lake. [`is_in`](Areas#which-areas-contain-a-point) does.

## Box

A bounding box `(south,west,north,east)` gives the southern latitude, western longitude, northern latitude and eastern longitude of a rectangle.

```overpassql
[out:json];
node[amenity=bench](47.13,9.50,47.15,9.53);
out;
```

If west is greater than east, the box crosses the 180th meridian, as in `(-20,175,-15,-175)`. South must be less than or equal to north.

To reuse the same box throughout a query, use the [setting `[bbox:]`](Settings#bbox).

## Around

The radius gives the maximum distance in metres.

```overpassql
[out:csv(::type, ::id, amenity, name)];
nwr[amenity](around:100,47.1410,9.5209);
out;
```

### Along a line

You can specify several pairs of coordinates to form a line. This finds drinking water within 200 m of a planned walk.

```overpassql
[out:json];
node[amenity=drinking_water](around:200,47.141,9.521,47.144,9.524,47.150,9.520);
out;
```

### Near other elements

`around.a` measures the distance from the elements in set `a`. Without a set name, `around` uses the default set.

```overpassql
[out:csv(::type, ::id, name)][bbox:47.05,9.47,47.27,9.64];
node[highway=bus_stop]->.stops;
nwr[tourism=hotel](around.stops:150);
out;
```

The distance is measured to the nearest node or line segment of an element. For ways and relations, the distance is measured to their lines. A point in the middle of a large park can be farther than the radius from its outline. To include the interior, combine the results with [`(area)`](Areas#closed-ways).

```overpassql
[out:json];
way[leisure=park](47.05,9.47,47.27,9.64)->.parks;
(
  node[amenity=bench](area.parks);
  node[amenity=bench](around.parks:20);
);
out;
```

Elements of the input set are also included if they match the other filters, since their distance is 0.

A radius of 0 finds nodes at the same position and ways that share it.

## Polygon

Give the polygon as a quoted list of at least three points, with latitude and longitude alternating and all numbers separated by spaces. The server closes the polygon automatically.

```overpassql
[out:json];
nwr[tourism](poly:"47.135 9.515 47.145 9.515 47.145 9.530 47.138 9.532");
out center;
```

GeoJSON has longitude first, so swap each pair of numbers when copying coordinates from it. To exclude a hole from a polygon, use a [difference](Sets#difference), since the filter cannot describe a hole directly.

A way that only touches the edge of the polygon counts as inside.

For a town, a region or a country, an [area](Areas) is shorter and more precise.
