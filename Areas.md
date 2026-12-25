An area is a surface you can search inside. There are two kinds.

- **Areas of relations.** The server computes them from relations with a `name` and either type `multipolygon`, type `boundary` or an `admin_level`, and from relations with `postal_code` or `addr:postcode`. The area id is the relation id plus 3600000000.
- **Closed ways.** Any way whose first and last nodes are the same can be used as an area. It keeps its type and id.

## Search in an area

Find the area by its tags, then use `(area)` to search inside it.

```overpassql
[out:json];
area[name="Vaduz"][admin_level=8];
nwr[amenity=cafe](area);
out center;
```

To search within the same area several times, save it in a named set.

```overpassql
[out:json];
area["ISO3166-1"=LI]->.country;
(
  nwr[tourism=museum](area.country);
  nwr[tourism=gallery](area.country);
);
out center;
```

A name alone is often ambiguous. "Vaduz" could be a municipality, a park or a restaurant garden. Narrow the search with `admin_level`, `boundary`, `ISO3166-1` for countries, `ISO3166-2` for regions or `wikidata`. This query shows which areas match a name.

```overpassql
[out:csv(::type, ::id, name, admin_level, boundary)];
area[name="Vaduz"];
out;
```

An empty answer usually means that the area was not found. Check the spelling in the local language, or use `"name:en"`.

`area` returns both areas computed from relations and closed ways. To leave out the ways, filter for a tag that borders usually have, such as `[admin_level]`, or remove them with `(._; - way._;);`.

Overpass QL is not made to search for an address or a place name in free text. A geocoder does that, such as the [geocoding API of overpass.ch](https://overpass.ch/geocoding), which also gives the id of the relation.

If you know the relation id, add 3600000000 to get its area id. Relation 1155956 represents the municipality of Vaduz.

```overpassql
[out:json];
node[amenity=cafe](area:3601155956);
out;
```

## What counts as inside

| Element | It is inside when |
|---|---|
| Node | the point is inside or on the border |
| Way | a node or a part of a segment is inside. A way that runs along the border or touches it from outside does not count |
| Relation | one of its member nodes or ways is inside |

If the set contains several areas, an element only needs to be inside one. To search their overlap across two sets, use both filters, as in `(area.a)(area.b)`.

Boxes, `around` and `poly` do not restrict searches for computed areas. For example, `area(47.1,9.5,47.2,9.6)` returns every computed area on the server and the closed ways in the box. Use [`is_in`](#which-areas-contain-a-point) to find areas by location.

## Which areas contain a point

`is_in` returns the areas and closed ways that contain a point.

```overpassql
[out:csv(::type, ::id, name, admin_level)];
is_in(47.1410,9.5209);
out;
```

Without coordinates, it uses the nodes of the input set as points. This finds the municipality of each museum.

```overpassql
[out:csv(::type, name)][bbox:47.05,9.47,47.27,9.64];
node[tourism=museum];
foreach {
  out;
  is_in;
  area._[admin_level=8];
  out;
}
```

A point on the border counts as inside.

## From a relation to its area

`map_to_area` converts relations in the input set to their areas and retains closed ways. Use it to search areas within another area, such as each municipality of a country.

```overpassql
[out:csv(name, total)];
area["ISO3166-1"=LI];
rel(area)[boundary=administrative][admin_level=8];
foreach->.town {
  .town map_to_area->.a;
  nwr[amenity=restaurant](area.a);
  make row name=town.u(t["name"]), total=count(nwr);
  out;
}
```

A relation without an area is skipped without an error.

## From an area to its element

The server cannot print geometry for a computed area. `(pivot)` finds the element from which it was made.

```overpassql
[out:json];
is_in(47.1410,9.5209);
rel(pivot)[admin_level=8];
out geom;
```

`rel(pivot.a)` reads the areas from the set `a`.

## Closed ways

You can use a closed way directly as an area without `map_to_area`.

```overpassql
[out:json];
way[leisure=park](47.05,9.47,47.27,9.64);
node(area)[amenity=bench];
out;
```

To use a relation in the same way, convert it to an area first. If the set can contain both relations and closed ways, add `map_to_area;`.

Many large parks and lakes are multipolygon relations, so include relations in your search to find them.

```overpassql
[out:json];
wr[leisure=park](47.05,9.47,47.27,9.64);
map_to_area;
node(area)[amenity=bench];
out;
```

A multipolygon without a `name` or postcode does not have an area.

## How current are areas?

The server computes areas from relations separately, for example once a day. The answer header gives the time in `timestamp_areas_base` in JSON or `areas` in XML. Closed ways do not need this step.

If a border is broken when the server computes the areas, the relation keeps its previous area. A new relation with a gap in its ring does not get an area.

In a query with [`[date:]`](History), closed ways have their shape from that date. Areas of relations are always the most recently computed ones.
