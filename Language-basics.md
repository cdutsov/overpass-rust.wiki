A query is a list of statements, each with a semicolon at the end. The server runs them in order.

```overpassql
[out:json];                                 // settings, optional
node[amenity=cafe](47.13,9.50,47.15,9.53);  // find
out;                                        // print
```

## Settings come first

[Settings](Settings) go in square brackets at the start of the query, with a single semicolon after the last bracket, as in `[out:json][timeout:25];`. A setting after the first statement is an error.

## Sets

A set is a collection of elements of any type, with each element stored once. Statements read their input from sets and write their results to sets.

The default set is called `_`. A statement uses it unless you name another one.

| Syntax | Meaning |
|---|---|
| `node[...]->.a;` | Write the result to the set `a` |
| `node.a[...];` | Read from the set `a` |
| `.a out;` | Print the set `a` |
| `.a;` | Copy `a` to the default set |
| `._` | The default set |

```overpassql
[out:csv(::type, ::id, name)];
way[highway][name="Städtle"](47.13,9.50,47.15,9.53)->.street;
node[amenity=cafe](around.street:50)->.cafes;
.cafes out;
```

Writing to a set replaces its previous contents. Set names can contain letters, digits and underscores, and must start with a letter or underscore. A set that has never been written is empty. Reading it is allowed, so a typo in a set name gives an empty answer.

[Sets](Sets) describes how to combine sets.

## Text

Text goes in double or single quotes, as in `"Bad Ragaz"` or `'Bad Ragaz'`. You can omit quotes around numbers and text made up entirely of ASCII letters, digits and underscores.

| Written | Valid |
|---|---|
| `[amenity=cafe]` | yes |
| `[layer=-1]` | yes |
| `["addr:street"="Städtle"]` | yes, quotes are needed for `:` and `ä` |
| `[addr:street=Städtle]` | no |

Within quotes, a backslash starts an escape sequence representing a special character.

| Escape | Character |
|---|---|
| `\"` `\'` | the quote |
| `\\` | the backslash |
| `\n` | line break |
| `\t` | tab |
| `\u00e9` | the character with this hexadecimal code, in this case é |

`\u` takes four hexadecimal digits. For a character above U+FFFF, such as an emoji, write the character itself. In regular expressions, write two backslashes because the text is decoded before the pattern is evaluated. For example, `"\\."` matches a dot.

Keywords, set names, tag keys and tag values are case-sensitive.

## Numbers

A number must have a digit before the decimal point. `0.5` is valid and `.5` is an error. In a [setting](Settings) or an [expression](Expressions), a whole number starting with `0` is read as octal (base 8), so `010` is 8.

## Dates

A date is text in the form `"2026-01-15T00:00:00Z"`, in UTC. You can omit the time only in the function [`date()`](Expressions#dates).

## Comments

```overpassql
/* A comment
   over several lines */
node(47.140,9.520,47.142,9.523)[amenity];  // to the end of the line
out;
```

## Brackets

| Brackets | Used for |
|---|---|
| `[...]` | Settings and tag filters |
| `(...)` | Other filters, unions, arguments |
| `{...}` | The body of `foreach`, `for`, `if`, `complete`, `retro`, `compare`. `(...)` works too |

## Line breaks and spaces

Line breaks and spaces outside quotes do not affect the query. A whole query can fit on one line.

## Overpass Turbo shortcuts

[Overpass Turbo](https://wiki.openstreetmap.org/wiki/Overpass_turbo/Extended_Overpass_Turbo_Queries) replaces shortcuts in double braces, such as `{{bbox}}`, `{{center}}` and `{{geocodeArea:Vaduz}}`, before sending the query. A server that receives the shortcuts directly returns a parse error. Use **Export → Query** in Overpass Turbo to get the query with the values filled in.

## Files

Save queries with the file extension `.overpassql`. Editors and GitHub recognize it.
