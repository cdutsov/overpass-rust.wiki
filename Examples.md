Each example is a complete query. To use it for another location, change the area or bounding box.

- [Places](#places)
- [Near and far](#near-and-far)
- [Streets](#streets)
- [Routes](#routes)
- [Tables and statistics](#tables-and-statistics)
- [Missing data](#missing-data)
- [Changes](#changes)
- [Files](#files)

## Places

**Cafés, bars and restaurants in a town**, as points:

```overpassql
[out:json];
area[name="Vaduz"][admin_level=8];
nwr[amenity=cafe|bar|restaurant](area);
out tags center;
```

`[amenity=cafe|bar|restaurant]` requires overpass-rust 0.4.0 or later. On other servers, use `[amenity~"^(cafe|bar|restaurant)$"]`.

**The border of a municipality:**

```overpassql
[out:json];
rel[boundary=administrative][admin_level=8][name="Vaduz"];
out geom;
```

**All municipalities of a country**, with their Wikidata ids:

```overpassql
[out:csv(name, wikidata)];
area["ISO3166-1"=LI];
rel(area)[boundary=administrative][admin_level=8];
out tags;
```

**Which municipality and country is this?**

```overpassql
[out:csv(admin_level, name)];
is_in(47.1410,9.5209);
area._[boundary=administrative];
out;
```

**Peaks above 2,000 m:**

```overpassql
[out:csv(name, ele)];
area["ISO3166-1"=LI];
node(area)[natural=peak](if: number(t["ele"]) > 2000);
out;
```

## Near and far

**Hotels within 200 m of a bus stop:**

```overpassql
[out:json];
nwr[tourism=hotel](47.05,9.47,47.27,9.64)->.hotels;
node[highway=bus_stop](around.hotels:200)->.stops;
nwr.hotels(around.stops:200);
out center;
```

**Hotels farther than 200 m from every bus stop:**

```overpassql
[out:json];
nwr[tourism=hotel](47.05,9.47,47.27,9.64)->.hotels;
node[highway=bus_stop](around.hotels:200)->.stops;
(.hotels; - nwr.hotels(around.stops:200););
out center;
```

**Playgrounds in parks:**

```overpassql
[out:json][bbox:47.05,9.47,47.27,9.64];
wr[leisure=park];
map_to_area;
nwr[leisure=playground](area);
out center;
```

**Drinking water along a hiking route:**

```overpassql
[out:json][bbox:47.05,9.47,47.27,9.64];
rel[route=hiking][name="Via Alpina Red R58"];
way(r)->.path;
node[amenity=drinking_water](around.path:300);
out;
```

## Streets

**All street names, each once:**

```overpassql
[out:csv(name; false)];
area[name="Vaduz"][admin_level=8];
way(area)[highway][name];
for (t["name"]) {
  make street name=_.val;
  out;
}
```

**Where two streets meet:**

```overpassql
[out:json][bbox:47.13,9.50,47.15,9.53];
way[highway][name="Städtle"]->.a;
way[highway][name="Rathausgasse"]->.b;
node(w.a)(w.b);
out;
```

**Dead ends** (nodes at the end of a street that belong to no other street):

```overpassql
[out:json];
way[highway=residential](47.13,9.50,47.15,9.53)->.streets;
node(w.streets:1,-1)->.ends;
way(bn.ends)[highway]->.all;
node.ends(way_link.all:1);
out;
```

**Length of the cycleways:**

```overpassql
[out:csv(ways, km)];
way[highway=cycleway](47.05,9.47,47.27,9.64);
make total ways=count(ways), km=sum(length())/1000;
out;
```

**Addresses in a street:**

```overpassql
[out:csv("addr:street", "addr:housenumber", "addr:postcode", "addr:city")][bbox:47.05,9.47,47.27,9.64];
nwr["addr:street"="Städtle"]["addr:housenumber"];
out tags;
```

## Routes

**Bus lines that pass nearby:**

```overpassql
[out:csv(ref, name, from, to)];
rel[route=bus](around:300,47.1410,9.5209);
out tags;
```

**Bus lines serving each bus stop:**

```overpassql
[out:csv(stop, lines)];
node[highway=bus_stop](47.13,9.51,47.15,9.53);
foreach->.stop {
  rel(bn.stop)[route=bus];
  make row stop=stop.u(t["name"]), lines=set(t["ref"]);
  out;
}
```

**A route with its geometry:**

```overpassql
[out:json][bbox:47.05,9.47,47.27,9.64];
rel[route=bicycle][name="Rhein-Route"];
out geom(47.05,9.47,47.27,9.64);
```

## Tables and statistics

**Number of restaurants per municipality:**

```overpassql
[out:csv(name, restaurants)];
area["ISO3166-1"=LI];
rel(area)[boundary=administrative][admin_level=8];
foreach->.town {
  .town map_to_area->.a;
  nwr[amenity=restaurant](area.a);
  make row name=town.u(t["name"]), restaurants=count(nwr);
  out;
}
```

**How often does each value of a tag occur?**

```overpassql
[out:csv(building, number)];
way[building](47.13,9.50,47.15,9.53);
for (t["building"]) {
  make row building=_.val, number=count(ways);
  out;
}
```

**Which tag keys do elements of a given kind have?**

```overpassql
[out:csv(key, number)];
nwr[tourism=hotel](47.05,9.47,47.27,9.64);
for (keys()) {
  make row key=_.val, number=count(nwr);
  out;
}
```

**Everything with the same name as a street:**

```overpassql
[out:csv(::type, ::id, name)][bbox:47.13,9.50,47.15,9.53];
way[highway][name="Rathausgasse"]->.street;
nwr[name](if: t["name"] == street.u(t["name"]));
out;
```

## Missing data

**Restaurants without opening hours:**

```overpassql
[out:json];
nwr[amenity=restaurant][!opening_hours](47.05,9.47,47.27,9.64);
out center;
```

**Recycling containers without tags specifying accepted materials**, with overpass-rust 0.4.0:

```overpassql
[out:json];
node[amenity=recycling][!~"^recycling:"](47.05,9.47,47.27,9.64);
out;
```

**Streets without a name:**

```overpassql
[out:json];
way[highway=residential][!name](47.13,9.50,47.15,9.53);
out geom;
```

**Bus stops that are not in a route:**

```overpassql
[out:csv(::id, name)][bbox:47.05,9.47,47.27,9.64];
node[highway=bus_stop]->.all;
rel(bn.all)[type=route];
node(r)->.served;
(.all; - .served;);
out;
```

**Multipolygons with an unusual role:**

<!-- check: empty -->
```overpassql
[out:csv(::id, name, roles)][bbox:47.05,9.47,47.27,9.64];
rel[type=multipolygon](if:
  count_members() > count_by_role("outer") + count_by_role("inner"));
convert mp ::id=id(), name=t["name"], roles=per_member(role());
out;
```

**Names with a space at the start or the end:**

<!-- check: empty -->
```overpassql
[out:json][bbox:47.05,9.47,47.27,9.64];
nwr[name~"^ | $"];
out tags center;
```

## Changes

All examples in this section except the first need a server with [history](History).

**Elements created or edited since a date:**

```overpassql
[out:csv(::type, ::id, ::timestamp, ::user, name)];
nwr(47.05,9.47,47.27,9.64)(newer:"2026-01-15T00:00:00Z");
out meta;
```

**Changes over a month, with the earlier state:**

```overpassql
[adiff:"2026-01-15T00:00:00Z","2026-02-15T00:00:00Z"];
nwr[amenity](47.05,9.47,47.27,9.64);
out meta geom;
```

**All versions of an element:**

```overpassql
[out:csv(::version, ::timestamp, ::user, name)];
timeline(node, 4759902921);
for (t["created"]) {
  retro (_.val) {
    node(4759902921);
    out meta;
  }
}
```

**A deleted element**, as it was on a date when it still existed:

```overpassql
[out:xml][date:"2026-01-15T00:00:00Z"];
node(4759754443);
out meta;
```

**The map as it was:**

```overpassql
[out:json][date:"2026-01-15T00:00:00Z"];
way[building](47.140,9.520,47.142,9.523);
out geom;
```

## Files

**An extract of the roads for osm2pgsql or osmium**, with overpass-rust 0.4.0:

```overpassql
[out:pbf][bbox:47.13,9.50,47.15,9.53];
way[highway];
(._; >;);
out meta;
```

**All data in a small region for JOSM:**

```overpassql
[out:xml];
nwr(47.140,9.520,47.142,9.523);
(._; >;);
out meta;
```
