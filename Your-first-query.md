This query lists the cafés of Vaduz with their names.

```overpassql
[out:json][timeout:25];
area[name="Vaduz"][admin_level=8];
node[amenity=cafe](area);
out;
```

Here is what each line does.

1. `[out:json][timeout:25];` contains optional [settings](Settings). The server returns the result in JSON and stops the query after 25 seconds.
2. `area[name="Vaduz"][admin_level=8];` finds the [area](Areas) of the municipality. The square brackets filter by tags (pairs of a key and a value). The server stores the result in the default set, a collection of elements that the next statement can read.
3. `node[amenity=cafe](area);` finds nodes (points on the map) with the tag `amenity=cafe` inside that area. These nodes replace the area in the default set.
4. `out;` prints the elements in the default set. A query without `out` returns an empty answer.

Each statement ends with a semicolon.

## Ways and relations too

Some cafés are mapped as building outlines, which are ways (lists of nodes). `nwr` asks for nodes, ways and relations (groups of elements). Ways have coordinates only through their nodes, so `out center` adds a point at the centre of the box around each way.

```overpassql
[out:json][timeout:25];
area[name="Vaduz"][admin_level=8];
nwr[amenity=cafe](area);
out center;
```

## A table

With [`[out:csv(...)]`](Output-formats#csv) the answer is a table that a spreadsheet can open. Names prefixed with `::` select fields such as the element type and id. The other names select tag values.

```overpassql
[out:csv(::type, ::id, ::lat, ::lon, name, opening_hours)];
area[name="Vaduz"][admin_level=8];
nwr[amenity=cafe](area);
out center;
```

## Send it

In a browser, [Overpass Turbo](https://overpass-turbo.eu) runs a query and draws the answer on a map. You can enter the address of another server in its settings.

On the command line, send the query as the form field `data`:

```sh
curl http://localhost:8080/api/interpreter \
  --data-urlencode 'data=[out:json];node[amenity=cafe](47.13,9.50,47.15,9.53);out;'
```

In Python:

```python
import requests

query = "[out:json];node[amenity=cafe](47.13,9.50,47.15,9.53);out;"
r = requests.post("http://localhost:8080/api/interpreter", data={"data": query}, timeout=60)
r.raise_for_status()
answer = r.json()
if "remark" in answer:          # the query stopped early
    raise RuntimeError(answer["remark"])
for e in answer["elements"]:
    print(e["id"], e["lat"], e["lon"], e.get("tags", {}).get("name"))
```

Check for `remark` because a query that runs out of time or memory still returns HTTP status 200. See [HTTP API](HTTP-API#errors-while-the-query-runs).

## Next

- [Tag filters](Tag-filters) for other ways to match tags
- [Location filters](Location-filters) for boxes and distances
- [Examples](Examples) to copy from
