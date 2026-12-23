Expressions compute values. The table shows where they work.

| Syntax | Evaluated for |
|---|---|
| [`(if: ...)`](Query-statement#by-expression) | each element of a query |
| [`for (...)`](Loops-and-conditions#for) | each element of the set |
| [`convert`](Derived-elements#convert) | each element of the set |
| [`make`](Derived-elements#make), [`if (...)`](Loops-and-conditions#if), [`retro (...)`](History#retro) | whole sets only |

Functions that read an individual element, such as `t["name"]` or `length()`, work in the first three rows. In the last row, wrap them in a function that summarizes a set, such as `set(t["name"])` or `sum(length())`.

- [Values](#values)
- [Operators](#operators)
- [The element](#the-element)
- [Members](#members)
- [Whole sets](#whole-sets)
- [Numbers and text](#numbers-and-text)
- [Dates](#dates)
- [Lists in a tag](#lists-in-a-tag)
- [Geometry](#geometry)

## Values

All values except [geometries](#geometry) are text. Numeric values are text that can be read as a number. True and false are `1` and `0`. Put literal text in quotes. Numbers do not need quotes.

A value is false when it is empty or equals 0. All other values are true, including `"no"` and `"false"`.

A tag that an element does not have gives an empty value.

## Operators

Operators with higher precedence are evaluated first. The table lists them in increasing precedence.

| Operator | Result |
|---|---|
| `a ? b : c` | `b` if `a` is true, else `c` |
| `a \|\| b` | or |
| `a && b` | and |
| `==` `!=` | equal, not equal |
| `<` `<=` `>` `>=` | less than, less than or equal to, greater than, greater than or equal to |
| `+` `-` | sum, difference. `+` joins text when one side is not a number |
| `*` `/` | product, quotient. There is no `%` |
| `!a` | not |

- The server compares two numbers numerically, and other values as text, byte by byte. `"9" < "10"` is true and `"9 m" < "10 m"` is false.
- `-`, `*` and `/` give `NaN` (not a number) if either operand is not a number. `/` performs division with decimal results, so `1/3` is `0.33333333333333`.
- Chains of `? :` group from the left. Use parentheses as in `a ? 1 : (b ? 2 : 3)`.
- A whole number with a leading 0 is read as octal (base 8), so `"010" + 0` is 8.

```overpassql
[out:csv(name, size)];
way[highway=residential][name](47.13,9.50,47.15,9.53);
convert street name = t["name"],
  size = length() > 500 ? "long" : (length() > 100 ? "medium" : "short");
out;
```

## The element

| Function | Gives |
|---|---|
| `t["key"]` | The value of a tag |
| `is_tag("key")` | 1 if the element has the key |
| `keys()` | All keys, for use in `for` only |
| `id()` | The id |
| `type()` | `node`, `way`, `relation`, `area`, or the name of a derived type |
| `version()` `timestamp()` `changeset()` `uid()` `user()` | [Metadata](Data-model#metadata) |
| `count_tags()` | Number of tags |
| `count_members()` | Number of nodes in a way or members in a relation |
| `count_distinct_members()` | The same, each one counted once |
| `count_members(nodes)` | Number of members of a given type in a relation (`nodes`, `ways` or `relations`) |
| `count_by_role("role")` | Number of members of a relation with this role. `count_by_role("role", ways)` also checks the type |
| `count_distinct_by_role("role")` | The same, each one counted once |
| `is_closed()` | 1 if a way ends where it starts, `NaW` for other element types |
| `length()` | Length of a way, or of all ways of a relation, in metres |
| `lat()` `lon()` | Position of a node, centre of the box around another element |

Find multipolygons with more than one outer way. (Several ways can form one ring.)

```overpassql
[out:csv(::id, name)];
rel[type=multipolygon](47.05,9.47,47.27,9.64)(if: count_by_role("outer") > 1);
out;
```

You can compare timestamps as text with `(if: timestamp() < "2015-01-01T00:00:00Z")`. Filtering by changeset requires an expression such as `(if: changeset() == 123)`.

## Members

`per_member(expression)` evaluates the expression for each member of a relation or each node of a way and joins the values with `;`. `per_vertex(expression)` evaluates it for the nodes of a way, excluding the two endpoints unless the way is closed.

Use the following functions inside the expression.

| Function | Gives |
|---|---|
| `pos()` | Position in the list, from 1 |
| `mtype()` | `node`, `way` or `relation` |
| `ref()` | Id of the member |
| `role()` | Role of the member |
| `angle()` | The angle of the turn at this node of a way, in degrees. 0 means straight ahead, with opposite signs for the two turning directions |

List the member roles of bus route relations.

```overpassql
[out:csv(name, roles)];
rel[route=bus](47.13,9.50,47.15,9.53);
convert line name = t["name"], roles = per_member(role());
out;
```

The joined values form a list, so [`lrs_max`](#lists-in-a-tag) finds the largest entry. A right angle is a turn of 90 degrees. This finds buildings with a corner angle below 60 degrees, or a turn of more than 120 degrees.

```overpassql
[out:json];
way[building](47.140,9.520,47.142,9.523)
  (if: lrs_max(per_vertex(abs(angle()))) > 120);
out geom;
```

## Whole sets

These functions read the default set or a named set, as in `a.count(ways)`. Write the name without a leading dot in expressions.

| Function | Gives |
|---|---|
| `count(nodes)` | Number of nodes. Also accepts `ways`, `relations`, `nwr`, `nw`, `nr`, `wr` and `deriveds` (areas and derived elements) |
| `u(expression)` | The common value if all elements agree, or `< multiple values found >` otherwise. Empty values are ignored |
| `set(expression)` | All distinct values, sorted and joined with `;` |
| `min(expression)` `max(expression)` | Smallest, largest value |
| `sum(expression)` | Sum |
| `gcat(geometry)` | All geometries combined into one geometry |
| `_.val` | The value of the group in [`for`](Loops-and-conditions#for) |

A named set lets a filter compare each element with elements in that set. This finds everything with the name of a certain street.

```overpassql
[out:csv(::type, ::id, name)][bbox:47.13,9.50,47.15,9.53];
way[highway][name="Rathausgasse"]->.street;
nwr[name](if: t["name"] == street.u(t["name"]));
out;
```

`min` and `max` compare numerically only if every value is a number. `sum` gives `NaN` if any value is non-numeric. A missing tag has an empty value, which is non-numeric. Filter for the tag first.

```overpassql
[out:csv(peaks, highest)];
node[natural=peak][ele](47.05,9.47,47.27,9.64);
make stat peaks = count(nodes), highest = max(number(t["ele"]));
out;
```

## Numbers and text

| Function | Gives |
|---|---|
| `number(x)` | The number at the start of the text, such as `5.5` for `number("5.5 m")`. Returns `NaN` if there is none |
| `is_number(x)` | 1 if the text starts with a number |
| `suffix(x)` | The text following the number, such as `m` for `suffix("5.5 m")` |
| `abs(x)` | The absolute value of the number |

Functions for converting to upper case, extracting parts of a string or replacing text are unavailable.

## Dates

| Function | Gives |
|---|---|
| `date(x)` | A numeric representation of the date, for comparisons only. Returns `NaD` if the value is not a date |
| `is_date(x)` | 1 if the text is a date |

`date()` also accepts a date given to the year, month or day.

```overpassql
[out:csv(name, start_date)][bbox:47.05,9.47,47.27,9.64];
nwr[start_date][name](if: date(t["start_date"]) < date("1900"));
out;
```

The difference of two dates is not a number of days.

## Lists in a tag

These functions work with semicolon-separated values such as `cuisine=pizza;pasta`. (*lrs* stands for "list represented set".) They ignore spaces around the entries.

| Function | Gives |
|---|---|
| `lrs_in("x", list)` | 1 if `x` is an entry of the list |
| `lrs_isect(a, b)` | Entries that are in both lists |
| `lrs_union(a, b)` | Entries from both lists, each once |
| `lrs_min(list)` `lrs_max(list)` | Smallest, largest entry |

```overpassql
[out:csv(name, cuisine)][bbox:47.05,9.47,47.27,9.64];
nwr[cuisine](if: lrs_in("pizza", t["cuisine"]));
out;
```

## Geometry

Geometry values have their own type. Use them with `::geom` or pass them to another geometry function from the table.

| Function | Gives |
|---|---|
| `geom()` | The geometry of the element |
| `center(g)` | Centre of the box around it |
| `hull(g)` | Convex hull (the smallest convex shape enclosing the geometry) |
| `trace(g)` | All lines, each part once, cut where they meet |
| `gcat(g)` | The geometries of a whole set as one |
| `pt(lat, lon)` | A point |
| `lstr(p, p, ...)` | A line through points |
| `poly(line, line, ...)` | A polygon from lines |

Find the convex hull enclosing all bus stops in a village.

```overpassql
[out:json];
node[highway=bus_stop](47.13,9.50,47.15,9.53);
make village ::geom = hull(gcat(geom())), stops = count(nodes);
out geom;
```
