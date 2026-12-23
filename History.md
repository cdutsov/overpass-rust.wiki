A server with history keeps the earlier versions of every element. It can answer for a past date and show what changed.

- [Data at a date](#data-at-a-date)
- [Differences](#differences) and [augmented differences](#augmented-differences)
- [`changed`](#changed), [`newer`](#newer), [by user](#by-user)
- [Versions of an element](#versions-of-an-element): `timeline`
- [`retro`](#retro)
- [`compare`](#compare)

Whether a server stores history and how far it goes back depends on [how it was set up](Running-a-server#history). A public Overpass API server usually has history starting on 2012-09-12, when OpenStreetMap changed its licence. Without history, these queries end with the message `Tried to use museum file but no museum files available on this instance.` (*Museum* and *attic* are names for historical data in Overpass API.)

Every date has the form `"2026-01-15T00:00:00Z"`, in UTC.

## Data at a date

`[date:"..."]` runs the whole query on the data as it was at the specified time.

```overpassql
[out:json][date:"2026-01-15T00:00:00Z"];
node[amenity=cafe](47.13,9.50,47.15,9.53);
out meta;
```

This also returns elements deleted since that date, for example if you want to restore one in JOSM. Tags, positions, node lists and members are returned as they were at the specified time. Areas computed from relations always use the current border.

## Differences

`[diff:"t1","t2"]` runs the query at both dates and prints the differences between the results. If you omit the second date, it compares against the current data. It works with `[out:xml]` only.

```overpassql
[diff:"2026-01-15T00:00:00Z","2026-02-15T00:00:00Z"];
node[amenity=cafe](47.13,9.50,47.15,9.53);
out meta;
```

Each difference appears as an `<action>` element.

| Type | Meaning | Holds |
|---|---|---|
| `create` | only in the newer result | the element |
| `delete` | only in the older result | `<old>` |
| `modify` | in both, but different | `<old>` and `<new>` |

```xml
<action type="modify">
<old>
  <node id="1" lat="47.1413077" lon="9.5210520" version="4" ...>
    <tag k="name" v="Vanini"/>
  </node>
</old>
<new>
  <node id="1" lat="47.1413077" lon="9.5210520" version="5" ...>
    <tag k="name" v="Vanini Bar"/>
  </node>
</new>
</action>
```

"Only in the older result" can mean that the element was deleted or that it no longer matches the query, for example because a café became a bar. An augmented difference tells them apart.

Versions between the two dates do not appear. A way also counts as changed if one of its nodes moved.

With a difference, `out` cannot appear inside a loop.

## Augmented differences

`[adiff:...]` returns the same differences and includes information about what happened to elements that left the result.

```overpassql
[adiff:"2026-02-15T00:00:00Z","2026-03-15T00:00:00Z"];
node[amenity=cafe](47.13,9.50,47.15,9.53);
out meta;
```

A `delete` action also has a `<new>` part.

| `visible` | Meaning |
|---|---|
| `false` | The element was deleted. Version, time and user are those of the deletion |
| `true` | The element still exists and no longer matches the query. Version, time and user are those of its last change |

## changed

`(changed:"t1","t2")` keeps elements that changed between two dates. The answer contains their current versions.

```overpassql
[out:csv(::type, ::id, ::timestamp, name)];
nwr(changed:"2026-01-15T00:00:00Z","2026-02-15T00:00:00Z")(47.13,9.50,47.15,9.53);
out meta;
```

| Form | Changed |
|---|---|
| `(changed:"t1","t2")` | between the dates |
| `(changed:"t1")` | since the date |
| `(changed)` in a query with `[diff:]` or `[adiff:]` | between the two dates of the setting |

A way counts as changed if one of its nodes moved, even if the timestamp on the way is older. Deleted elements do not appear. For those, use a [difference](#differences).

To see all changes in a place, with the state before and after, use the following query.

```overpassql
[adiff:"2026-01-15T00:00:00Z","2026-02-15T00:00:00Z"];
nwr(changed)(47.13,9.50,47.15,9.53);
out meta geom;
```

## newer

`(newer:"t")` keeps elements whose current version is from that time or later. It reads the metadata only, so it works without history.

## By user

| Filter | Keeps elements |
|---|---|
| `(user:"name")`, `(uid:1)` | whose current version was saved by this user |
| `(user_touched:"name")`, `(uid_touched:1)` | any version of which was saved by this user |

The `user` and `uid` filters work without history.

```overpassql
[out:json];
node(uid_touched:900001)(47.13,9.50,47.15,9.53);
out meta;
```

To include several users, write `(user:"Anna","Ben")` or `(uid_touched:1,2)`.

## Versions of an element

`timeline(type, id)` returns one derived element for each version of the specified element.

```overpassql
[out:csv(refversion, created, expired)];
timeline(node, 4759902921);
out;
```

| Tag | Holds |
|---|---|
| `reftype`, `ref` | Type and id of the element |
| `refversion` | The version |
| `created` | When it was saved |
| `expired` | When the next version replaced it. Missing for the current one |

`timeline(node, 4759902921, 5)` returns version 5 only.

## retro

`retro ("t") {...}` runs its block on the data as it was at a specified date. The date can be an [expression](Expressions). You can use several dates with `retro` in a single query, while `[date:]` sets the date for the whole query.

Together with `timeline`, this lets you print every version of an element.

```overpassql
[out:csv(::version, ::timestamp, name, amenity)];
timeline(node, 4759902921);
for (t["created"]) {
  retro (_.val) {
    node(4759902921);
    out meta;
  }
}
```

Count elements at several dates.

```overpassql
[out:csv(date, cafes)];
retro ("2026-01-15T00:00:00Z") {
  node[amenity=cafe](47.05,9.47,47.27,9.64);
  make row date="2026-01-15", cafes=count(nodes);
  out;
}
retro ("2026-03-15T00:00:00Z") {
  node[amenity=cafe](47.05,9.47,47.27,9.64);
  make row date="2026-03-15", cafes=count(nodes);
  out;
}
```

The block can read sets created outside it. Sets written inside are discarded when the block ends.

## compare

`compare` works in a query with `[diff:]` or `[adiff:]`. It computes the differences between the input set at the two dates. With `delta`, it keeps only elements for which an expression gives different values. This finds amenities, such as cafés, with a new name and excludes those with other edits.

```overpassql
[diff:"2026-01-15T00:00:00Z","2026-03-15T00:00:00Z"];
nwr[amenity](47.13,9.50,47.15,9.53);
compare (delta: t["name"]);
out meta;
```

An element that did not exist at one of the dates has an empty value for that date, so new and deleted elements with a name appear too.

| Form | |
|---|---|
| `compare ();` | all differences |
| `compare (delta: expression);` | only where the expression differs |
| `.a compare (...)->.b;` | with named sets |
| `compare (...) {...}` | runs the block for the older result, then for the newer result. `out` in the block prints `<action type="show_initial">` and `<action type="show_final">` |

In a query without `[diff:]` or `[adiff:]` the result is empty.
