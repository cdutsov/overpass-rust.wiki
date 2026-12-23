| Statement | Runs its block |
|---|---|
| [`foreach`](#foreach) | once for each element |
| [`for`](#for) | once for each distinct value |
| [`if`](#if) | when a condition is true |
| [`complete`](#complete) | until nothing new is found |

Write the block of statements inside `{...}` or `(...)`. [`retro`](History#retro) and [`compare`](History#compare) also use blocks for history.

## foreach

`foreach` takes the elements of a set one by one. At the start of each iteration, the default set holds that one element.

```overpassql
[out:csv(::type, ::id, name)];
rel[route=bus](47.13,9.50,47.15,9.53);
foreach {
  out;
  node(r)[highway=bus_stop];
  out;
}
```

With `foreach.a->.b`, set `a` is the input and `b` holds the current element.

```overpassql
[out:csv(name, stops)];
rel[route=bus](47.13,9.50,47.15,9.53)->.lines;
foreach.lines->.line {
  node(r.line)[highway=bus_stop];
  make row name=line.u(t["name"]), stops=count(nodes);
  out;
}
```

The loop follows the storage order on the server, regardless of id or name.

After the loop, the set used to hold each element is empty.

## for

`for` groups elements by the value of an [expression](Expressions) and runs once per group in alphabetical order. At the start of each iteration, the default set holds the group and `_.val` gives its value.

```overpassql
[out:csv(cuisine, places)];
nwr[amenity=restaurant](47.05,9.47,47.27,9.64);
for (t["cuisine"]) {
  make row cuisine=_.val, places=count(nwr);
  out;
}
```

Elements without the tag form a group with an empty value.

With `keys()`, each tag key is a group and an element belongs to a group for each key it has.

```overpassql
[out:csv(key, elements)];
node[amenity=cafe](47.05,9.47,47.27,9.64);
for (keys()) {
  make row key=_.val, elements=count(nodes);
  out;
}
```

With `for.a->.b (...)`, `a` is the input, `b` holds the group and `b.val` gives its value. Writing to `b` removes the value, so read it first.

After the loop, the set used to hold each group is empty.

## if

`if` evaluates its condition for whole sets. `count(nodes)` counts nodes in the default set and `a.count(nodes)` in set `a`. Write the set name without a leading dot. To test each element, use [`(if:...)`](Query-statement#by-expression).

A condition is false if its value is empty or equals 0, and true otherwise.

```overpassql
[out:json];
node[amenity=pharmacy](around:300,47.1410,9.5209);
if (count(nodes) == 0) {
  node[amenity=pharmacy](around:3000,47.1410,9.5209);
}
out;
```

Use `else` to run a different block when the condition is false.

```overpassql
[out:json];
nwr[building](47.140,9.520,47.142,9.523);
if (count(nwr) > 1000) {
  out count;
} else {
  out center;
}
```

## complete

`complete` repeats its block and adds the result to the set until an iteration finds nothing new. This follows a canal from one part of it to all connected ways of the same name.

```overpassql
[out:json][bbox:47.05,9.47,47.27,9.64];
way[waterway][name="Binnenkanal"](47.13,9.50,47.15,9.53);
complete {
  node(w);
  way(bn)[waterway][name="Binnenkanal"];
}
out geom;
```

`complete(10) {...}` limits the loop to 10 iterations. The default is 4096 and the maximum is 1048576.

With named sets, `complete.a->.b {...}` starts from `a`. In each iteration, `b` holds everything found so far, and the block writes the new elements to `a`.
