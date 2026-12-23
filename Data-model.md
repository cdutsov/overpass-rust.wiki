OpenStreetMap has three kinds of elements. Overpass QL adds areas and derived elements.

| Type | In a query | What it is |
|---|---|---|
| Node | `node` | A point with latitude and longitude |
| Way | `way` | An ordered list of nodes, representing a road, a river or an outline, for example |
| Relation | `rel` or `relation` | An ordered list of members (nodes, ways, relations), each with a role describing its purpose. Examples include bus routes and borders |
| Area | `area` | A surface the server computed from a relation. See [Areas](Areas) |
| Derived element | `derived` | An element that a query made with [`make` or `convert`](Derived-elements) |

An id identifies an element within its type. Node 1 and way 1 are unrelated.

## Tags

Every element can have tags, each made up of a key and a value, such as `amenity=cafe`. Each key can occur at most once per element. Mappers agree on the meaning of tags and document them in the [OpenStreetMap wiki](https://wiki.openstreetmap.org/wiki/Map_features). [Taginfo](https://taginfo.openstreetmap.org) shows which tags are in use and how often.

By convention, mappers separate several values in one tag with semicolons, as in `cuisine=pizza;pasta`. A query treats the whole value as one string. The [list functions](Expressions#lists-in-a-tag) work with its individual entries.

## Coordinates

Only nodes have coordinates. The shape of a way comes from its nodes, and the shape of a relation from its members. By default, `way[...]; out;` includes the node ids without their positions. [`out geom`, `out center` and `out bb`](Output#geometry) add geometry to the result.

Coordinates have seven decimal places, a precision of about 1 cm. Overpass QL writes latitude first, as in `47.14,9.52`. GeoJSON and most map libraries write longitude first.

## Closed ways and areas

A way whose first and last nodes are the same is closed. It can represent a building outline or a roundabout, for example, depending on its tags. Overpass QL can use every closed way as an area.

A larger surface is represented by a relation of type `multipolygon` or `boundary`, whose member ways form closed rings.

## Metadata

`out meta` adds the following fields to each element.

| Field | What it is |
|---|---|
| version | 1 for a new element, one more with each change |
| timestamp | When this version was saved, in UTC |
| changeset | The id of the group of edits that included this change |
| user, uid | Name and id of the mapper who saved this version |

The metadata belongs to the element itself. When a node of a way moves, the node gets a new version and the way does not, although its shape changed.

Public data extracts from Geofabrik omit changeset and user information, so a server using these extracts returns empty values or 0 for these fields.

## Data at a date

A server that keeps [history](History) can answer queries for a past date. Other servers hold only the current version of each element.
