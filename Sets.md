[Language basics](Language-basics#sets) explains how to read and write sets. This page covers combining and copying them.

| | Syntax |
|---|---|
| [Union](#union) | `(a; b; c;);` |
| [Difference](#difference) | `(a; - b;);` |
| [Intersection](#intersection) | `node.a.b;` |
| [Copy](#copy) | `.a->.b;` |

## Union

A union combines the results of statements in parentheses. End each statement with a semicolon and add one after the closing parenthesis.

```overpassql
[out:json];
(
  node[amenity=cafe](47.13,9.50,47.15,9.53);
  node[shop=bakery](47.13,9.50,47.15,9.53);
);
out;
```

The result contains each element once, even if several statements find it. You can store it in a named set.

```overpassql
[out:json];
(
  node[amenity=cafe](47.13,9.50,47.15,9.53);
  node[shop=bakery](47.13,9.50,47.15,9.53);
)->.food;
.food out;
```

At the start of a union, `._` adds the previous contents of the default set, as in `(._; >;);`.

A statement in a union can read the results of earlier statements. In `(way[...]; >;);`, the `>` starts from the ways.

`out` cannot appear inside a union.

When the statements differ only in the element type, `nwr` is shorter. When they differ only in the value of one tag key, use a [list of values](Tag-filters#lists-of-values).

## Difference

A difference removes the second result from the first. Separate the two statements with a minus sign.

```overpassql
[out:json];
area[name="Vaduz"][admin_level=8]->.town;
(
  way[building](area.town);
  - way[building]["addr:housenumber"](area.town);
);
out center;
```

A difference always has two operands. To exclude several results, use a union as the second operand.

```overpassql
[out:json][bbox:47.13,9.50,47.15,9.53];
(
  node[amenity];
  - (node[amenity=bench]; node[amenity=waste_basket];);
);
out;
```

For tags of the same element, a filter is enough, as in `way[building][!"addr:housenumber"]`. Use a difference for conditions that a filter cannot express, such as "not near" or "not a member".

```overpassql
[out:csv(name)][bbox:47.05,9.47,47.27,9.64];
node[highway=bus_stop]->.all;
rel[route=bus];
node(r)->.served;
(.all; - .served;);
out;
```

## Intersection

A query on several sets keeps the elements that occur in every one of them.

```overpassql
[out:json];
node[amenity=restaurant](47.05,9.47,47.27,9.64)->.a;
node(around:300,47.1410,9.5209)->.b;
node.a.b;
out;
```

Most of the time one query with several filters is enough: `node[amenity=restaurant](around:300,47.1410,9.5209);`.

## Copy

`.a->.b;` copies a set. `.a;` copies it to the default set.

## Sets inside blocks

- A set written inside `(...)`, `foreach`, `for`, `if` or `complete` remains available after the block.
- After `(...)->.a;` the default set holds the last result written to it inside the union. The combined result is in `a`.
- After `foreach` and `for`, the loop set is empty. This is the default set unless you named another one. Print its contents inside the loop.
- A set written inside [`retro`](History#retro) or `compare` is discarded when the block ends.
