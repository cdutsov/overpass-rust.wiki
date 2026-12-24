A tag filter goes in square brackets after the element type. An element must match all filters, so `[amenity=cafe][name]` finds cafés with a name tag. The table uses `regex` for a regular expression (a text pattern).

| Filter | Keeps elements | |
|---|---|---|
| `[key]` | that have the key | |
| `[!key]` | that do not have the key | |
| `[key=value]` | with this value | |
| `[key!=value]` | with another value, or without the key | |
| `[key=a\|b\|c]` | with one of these values | overpass-rust only, since 0.4.0 |
| `[key!=a\|b\|c]` | with none of the listed values, or without the key | overpass-rust only, since 0.4.0 |
| `[key~"regex"]` | whose value matches the regular expression | |
| `[key!~"regex"]` | whose value does not match the regular expression, or without the key | |
| `[~"regex"~"regex"]` | with a tag whose key and value match | |
| `[!~"regex"]` | without a key that matches | overpass-rust only, since 0.4.0 |

Add `,i` after a regular expression to ignore case, as in `[name~"^bahnhof",i]`.

Keys and values containing characters other than ASCII letters, digits and underscores need [quotes](Language-basics#text), as in `["addr:street"="Städtle"]`. Numbers such as `-1` and `2.5` do not.

## Key and value

```overpassql
[out:json][bbox:47.05,9.47,47.27,9.64];
node[tourism=information][information!=guidepost];
out;
```

`[information!=guidepost]` also keeps elements without `information`. To require the key, use `[information][information!=guidepost]`.

The comparison requires an exact match, so `[cuisine=pizza]` does not find `cuisine=pizza;pasta`. For an entry in such a list, use a [regular expression](#a-value-in-a-list) or [`lrs_in`](Expressions#lists-in-a-tag).

A filter with an empty value, `[name=""]`, is ignored.

## Lists of values

**overpass-rust only, since 0.4.0.** Separate values with `|` to match any one of them.

```overpassql
[out:csv(name, place)][bbox:47.05,9.47,47.27,9.64];
node[place=city|town|village];
out;
```

With `!=`, the value must differ from every entry in the list. Elements without the key also match.

```overpassql
[out:json][bbox:47.13,9.50,47.15,9.53];
way[highway][highway!=footway|steps|path];
out geom;
```

- The entries are literal text. The dot in `[ref="A.1"|B]` matches a dot.
- Quote each value that contains spaces or punctuation, as in `[name="Bad Ragaz"|Sargans]`. A `|` inside quotes is part of the value. `[name="a|b"]` matches one value.
- An empty value in the list is left out, and a value given twice counts once.
- `,i` is not possible here. Use a regular expression.

On Overpass API, write `[place~"^(city|town|village)$"]`. In overpass-rust that gives the same elements. The list syntax is usually faster for short values such as `[ref=1|2]`, and for lists of more than 250 values.

## Regular expressions

`~` tests whether a regular expression matches any part of the value.

```overpassql
[out:csv(name)][bbox:47.05,9.47,47.27,9.64];
node[highway=bus_stop][name~"Post$|Bahnhof"];
out;
```

The pattern uses POSIX extended regular expression syntax.

| Pattern | Matches |
|---|---|
| `^`, `$` | the start, the end of the value |
| `.` | any character |
| `[abc]`, `[a-z]`, `[^a-z]` | one character from the list, from the range, or outside the range |
| `a*`, `a+`, `a?`, `a{2,3}` | zero or more, one or more, zero or one, or two to three occurrences of `a` |
| `(ab\|cd)` | one of the alternatives |
| `[[:digit:]]`, `[[:alpha:]]`, `[[:space:]]`, `[[:upper:]]` | a character class |
| `\\w`, `\\s`, `\\b` | a letter, digit or `_`; white space; a word boundary |
| `\\.`, `\\(` | the character itself |

- Write two backslashes for a regular expression escape. A single backslash is removed by the query parser, so `"\."` becomes `.` and matches any character.
- `\\d` matches the letter d. Use `[0-9]` to match a digit.
- Without `^` and `$`, the pattern can match part of a value. `[highway~"path"]` also finds `bridlepath`.
- `[à-ü]` works in overpass-rust. Overpass API rejects ranges with letters outside ASCII.
- Back-references such as `\\1` are not available in overpass-rust.

`[key~"."]` keeps elements whose value is not empty.

An empty pattern is ignored: `[name~""]` and `[name!~""]` both mean `[name]`. Use `[!name]` for elements without a name.

### A value in a list

`cuisine=pizza;pasta` holds two values. This query finds `pizza` as a whole entry.

```overpassql
[out:csv(name, cuisine)][bbox:47.05,9.47,47.27,9.64];
nwr[cuisine~"(^|; *)pizza( *;|$)"];
out;
```

### Upper and lower case

```overpassql
[out:csv(name)][bbox:47.05,9.47,47.27,9.64];
nwr[amenity=restaurant][name~"gasthof|restaurant",i];
out;
```

Case-insensitive matching also works for letters such as `ä` and `é`. Accents matter, so `[name~"cafe",i]` does not find "Café". List the alternatives as in `[name~"caf[eé]",i]`.

## Matching keys

`[~"key regex"~"value regex"]` looks for a tag whose key and value match the two patterns. This query finds everything with an address.

```overpassql
[out:json][bbox:47.140,9.520,47.142,9.523];
nwr[~"^addr:"~"."];
out tags;
```

`,i` applies to both patterns. A key pattern also requires a value pattern. Both `[~"^addr:"]` and `[~"^addr:"!~"x"]` cause errors.

### No key matches

**overpass-rust only, since 0.4.0.** `[!~"regex"]` keeps elements without a matching key, including elements without tags. This finds recycling containers whose tags do not specify which materials they accept.

```overpassql
[out:json][bbox:47.05,9.47,47.27,9.64];
node[amenity=recycling][!~"^recycling:"];
out;
```

On Overpass API, use a [difference](Sets#difference) to remove the matches.

```overpassql
[out:json][bbox:47.05,9.47,47.27,9.64];
(
  node[amenity=recycling];
  - node[amenity=recycling][~"^recycling:"~"."];
);
out;
```

## Numbers

Tag values are text, and a tag filter compares them as text. Use an [expression](Expressions) for a numeric comparison.

```overpassql
[out:csv(::id, name, ele)][bbox:47.05,9.47,47.27,9.64];
node[natural=peak](if: number(t["ele"]) > 2000);
out;
```
