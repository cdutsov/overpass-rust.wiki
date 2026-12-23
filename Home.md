Overpass QL is the query language of the [Overpass API](https://wiki.openstreetmap.org/wiki/Overpass_API) for OpenStreetMap data. This wiki describes the language as implemented by [overpass-rust](https://github.com/cdutsov/overpass-rust), including features shared with Overpass API 0.7.62 and additions in overpass-rust.

If you know Overpass QL already, read [Additions and differences](Additions-and-differences). If you are new to it, start with [Your first query](Your-first-query).

> **Note:** version 0.4.0 is not released yet. Syntax marked "since 0.4.0" comes with the next release.

## Learn

| Page | What it covers |
|---|---|
| [Your first query](Your-first-query) | A query explained line by line, and how to send it |
| [Data model](Data-model) | Nodes, ways, relations, areas, metadata |
| [Language basics](Language-basics) | Statements, sets, text, numbers, comments |
| [Examples](Examples) | Queries for common tasks |
| [Fast queries](Fast-queries) | How to write queries that run faster |
| [Glossary](Glossary) | Terms used in this wiki |

## Reference

| Page | What it covers |
|---|---|
| [Quick reference](Quick-reference) | The whole language on one page |
| [Settings](Settings) | `[out:]`, `[timeout:]`, `[maxsize:]`, `[bbox:]`, `[date:]`, `[diff:]`, `[adiff:]` |
| [Query statement](Query-statement) | `node`, `way`, `rel`, `nwr` and every filter |
| [Tag filters](Tag-filters) | `[key=value]`, lists of values, regular expressions |
| [Location filters](Location-filters) | Bounding box, `around`, `poly` |
| [Areas](Areas) | `area[...]`, `(area)`, `is_in`, `map_to_area`, `pivot` |
| [Recursion](Recursion) | `>`, `<`, `(w)`, `(r)`, `(bn)` to find members of elements and the elements that contain them |
| [Sets](Sets) | Union, difference, intersection, named sets |
| [Loops and conditions](Loops-and-conditions) | `foreach`, `for`, `if`, `complete` |
| [Derived elements](Derived-elements) | `make`, `convert` |
| [Expressions](Expressions) | Operators and functions |
| [Output](Output) | The `out` statement |
| [Output formats](Output-formats) | XML, JSON, CSV, PBF |
| [History](History) | Data at a past date, differences, versions of an element |
| [XML query language](XML-query-language) | The older syntax with XML elements |

## Server

| Page | What it covers |
|---|---|
| [HTTP API](HTTP-API) | Endpoints, parameters, status codes |
| [Errors and limits](Errors-and-limits) | Messages and what to do about them |
| [Running a server](Running-a-server) | Import, updates, areas, options |

## How to read these pages

- **overpass-rust only** marks syntax that Overpass API 0.7.62 rejects with a parse error. The version next to it is the first overpass-rust release to support it.
- Other syntax works on both programs. [Additions and differences](Additions-and-differences#different-answers) lists the cases in which their answers or errors differ.
- The examples are complete queries. Most use places in Liechtenstein, so they are small enough for any server and also run on the [Geofabrik extract for Liechtenstein](https://download.geofabrik.de/europe/liechtenstein.html).

A mistake on a page, or something missing? [Open an issue](https://github.com/cdutsov/overpass-rust/issues).
