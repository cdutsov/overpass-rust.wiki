overpass-rust consists of a single program, `overpass`, which stores its database in one directory.

## Build

```sh
git clone https://github.com/cdutsov/overpass-rust
cd overpass-rust
cargo build --release --locked
B=target/release/overpass
```

`Cargo.toml` specifies the minimum Rust version. `$B --help` and `$B <command> --help` list all options.

## Import

```sh
$B --db data/db import liechtenstein-latest.osm.pbf
$B --db data/db make-areas
```

The input can be a `.osm.pbf`, `.osm` or `.osc` file. The last two can also be compressed with `.gz` or `.bz2`. When a file is sorted by type (nodes, then ways, then relations), as planet files and extracts are, the program imports it in one pass. This works even for the full planet file. A database with current data for the whole planet, including metadata and areas, takes about 196 GiB.

| Option | Default | |
|---|---|---|
| `--meta no` | `yes` | Leave out version, time, changeset and user |
| `--memory MiB` | 1024 | Memory for sorting |
| `--tmp DIR` | in the database directory | Directory for temporary files |
| `--timestamp T` | from the file | Data timestamp in the header of answers |
| `--attic` | off | Keep history from now on |
| `--history` | off | Import a file containing several versions of each element |
| `--since DATE` | | Keep history from this date onward |

`make-areas` computes the [areas](Areas) of relations. Without it, `area[...]` finds only closed ways.

## History

There are two ways to set up a database with [history](History).

- `import --attic` starts from a current-data file and keeps every change from then onward.
- `import --history` reads a [full history file](https://planet.openstreetmap.org/planet/full-history/), which contains all past versions of the elements. Files ending in `.osh` or `.osh.pbf` are automatically treated as history files. `--since 2012-09-12` imports history from the date commonly used by Overpass API servers.

History needs more disk space than current data alone.

## Serve

```sh
$B --db data/db serve --listen 127.0.0.1:8080
curl http://127.0.0.1:8080/api/interpreter \
  --data-urlencode 'data=[out:json];node[amenity=cafe](47.13,9.50,47.15,9.53);out;'
```

| Option | Default | |
|---|---|---|
| `--listen ADDR` | `127.0.0.1:8080` | Address and port |
| `--max-concurrent N` | twice the number of processor threads | Maximum concurrent queries |
| `--max-timeout S` | 1800 | Upper limit for `[timeout:]` |
| `--max-maxsize BYTES` | 4 GiB | Upper limit for `[maxsize:]` |
| `--max-space BYTES` | none | Upper limit for the sum of `[maxsize:]` of all running queries |
| `--max-query-size BYTES` | 1 MiB | Maximum query length in bytes |
| `--spool-max BYTES` | 4 GiB | Disk space for buffering answers for slow clients. 0 makes the query wait |
| `--threads N` | half the cores, at most 8 | Threads that the queries share for parallel work |

The server provides neither encryption nor login, and does not enforce per-user limits. Put a web server such as Caddy or nginx in front of it before making it available to others. Configure compression there too. To compress XML answers, add `application/osm3s+xml` to the list of content types to compress.

To use the server in [Overpass Turbo](https://overpass-turbo.eu), enter `http://localhost:8080/api/` under **Settings → Server**.

## Keep it current

```sh
$B --db data/db replicate
```

This downloads the change files (diffs) published after the imported file, applies them and waits for the next file. It runs alongside `serve`, and queries always see a complete state of the data. The download URL comes from the header of the imported file or from `--url`.

| Source | `--url` |
|---|---|
| Planet, every minute | `https://planet.openstreetmap.org/replication/minute` |
| Planet, every day | `https://planet.openstreetmap.org/replication/day` |
| A Geofabrik extract | from the file |

| Option | Default | |
|---|---|---|
| `--once` | | Apply the available diffs and stop |
| `--interval S` | 60 | Time between checks |
| `--batch N` | 60 | Number of diffs per batch |
| `--timeout S` | 180 | Maximum time for one download |
| `--sequence N` | from the database | Sequence number after which to resume |

`replicate` does not update the areas computed from relations. Run `make-areas` from time to time, for example every night.

To apply your own change files, use `$B --db data/db update changes.osc.gz`.

## Other commands

| Command | What it does |
|---|---|
| `query -q '...'` | Run a query without a server. It can also read a query from a file or standard input |
| `info` | Show the timestamp of the data, the replication state and the database size |
| `compact` | Rewrite the database without unused space |
| `check-ways` | Check the stored bounding boxes of ways. With `--repair`, also recompute them |

## Try it on a small extract

The repository includes a data extract for Monaco.

```sh
$B --db data/monaco import compat/data/monaco.osm.gz
$B --db data/monaco make-areas
$B --db data/monaco query -q '[out:csv(::id,name)];node[amenity=cafe];out;'
```
