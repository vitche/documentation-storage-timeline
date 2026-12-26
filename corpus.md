# Storage.Timeline — `corpus.md`

This file describes **Storage.Timeline** for LLMs, agents and the people who integrate it. It follows the [Code Morphing Manifesto](https://github.com/vitche/code-morphing-manifesto) and is complete on its own: you can integrate the database without opening the other files of this repository.

## Identity

- **Name:** Storage.Timeline
- **Repository:** https://github.com/vitche/documentation-storage-timeline (documentation and standards, no code)
- **Type:** time series database: an on-disk format, an embedded engine, an HTTP API and client libraries
- **Purpose:** stores sequences of timestamped values as plain append-only files that are easy to move, read and extend.
- **Structures built on top:** `Storage.Timeline.Graph` (a graph that changes over time) and `Storage.Timeline.Lifeline` (the history of a single object).
- **License:** GPL-3.0 for this repository. Check the license of each implementation separately.

**In scope:** appending records, reading a timeline from the beginning, whole-file operations.

**Out of scope:** queries, indexes, range reads, transactions, locking, updating or deleting single records, authentication. If you need them, build them in your application.

## Integration summary

| You need                                   | Use                                                                 |
|--------------------------------------------|---------------------------------------------------------------------|
| Local storage inside a Node.js process     | The engine, [nodejs-storage-timeline](https://github.com/vitche/nodejs-storage-timeline) |
| Access to a remote server from Node.js     | [nodejs-storage-timeline-client](https://github.com/vitche/nodejs-storage-timeline-client) |
| Access to a remote server from Python 3    | [python-storage-timeline-client](https://github.com/vitche/python-storage-timeline-client) |
| Access to a remote server from a shell     | [shell-storage-timeline-client](https://github.com/vitche/shell-storage-timeline-client) |
| Another language, local files              | Your own reader or writer of the [binary format](#binary-format)    |

The HTTP servers, the .NET engine and the R client exist, but this corpus has no public source for them. Do not invent their packages or commands.

## Install / setup

The packages are not published to npm. Install them from GitHub:

```bash
# Engine
npm install git+https://github.com/vitche/nodejs-storage-timeline.git

# Node.js client
npm install git+https://github.com/vitche/nodejs-storage-timeline-client.git

# Python client
pip install git+https://github.com/vitche/python-storage-timeline-client.git
```

- **Environment variables:** the libraries require none. `STORAGE_TIMELINE_URI` is the conventional name for the server address in applications.
- **Configuration files:** none.
- **Permissions:** the engine needs read and write access to the storage root directory, which must exist before the first call.

## Data models

### Hierarchy

```
storage_root/        <-- Storage: a directory
└── schema_1/        <-- Schema: a subdirectory, groups timelines
    └── timeline_1   <-- Timeline: a file, a sequence of records
```

There are no index or metadata files. Names become path components without any validation.

### Binary format

A timeline file is a sequence of records without a header or separators. Integers are signed, 64-bit and **big-endian**.

| Offset | Size              | Field        | Meaning                               |
|--------|-------------------|--------------|---------------------------------------|
| 0      | 8                 | Payload size | 8 + length of the value in bytes      |
| 8      | 8                 | Timestamp    | Unix time in milliseconds             |
| 16     | Payload size − 8  | Value        | Raw bytes                             |

The next record starts at offset `8 + payload size`. Example, the number `42` at `1634567890123`:

```
0000000000000010 0000017c93d6a4cb 000000000000002a
```

| JavaScript value | Stored as            | Read with                            |
|------------------|----------------------|--------------------------------------|
| Number           | 64-bit **integer**   | `nextNumber()`                       |
| String           | UTF-8                | `nextString()`                       |
| Buffer           | Unchanged            | `next()`                             |
| Object, array    | JSON as UTF-8        | `nextString()`, then `JSON.parse()`  |

The value type is not stored. Keep one type per timeline and document it in your project.

### `Storage.Timeline.Graph`

One record is one edge: `{"s": source, "t": target, "w": weight}`, stored as JSON. All three fields are required, and more can be added. For the state at a moment, take the latest edge of each `s` and `t` pair up to that moment. There is no standard way to mark a removed edge.

### `Storage.Timeline.Lifeline`

One timeline is the history of **exactly one object**. One record is a **delta**: a JSON Merge Patch (RFC 7396) with a JSON object at the top level.

- The timeline name is the object identifier. Do not repeat it in the deltas.
- The first delta is the initial state.
- `null` removes a field. Nested objects are merged. Arrays are replaced as a whole.
- Add the deltas in time order, and apply them in the stored order, starting from `{}`.
- Never change, remove or reorder existing deltas. Correct a mistake with a new delta.
- There is no standard way to mark a deleted object.

## Public surface area

### Engine (Node.js)

```javascript
const { Storage } = require('nodejs-storage-timeline');
```

All callbacks are Node-style, `callback(error, result)`. There is no promise API.

| Call                                        | Result                                                                   |
|---------------------------------------------|--------------------------------------------------------------------------|
| `new Storage(path)`                         | Storage object. Does not create the directory                            |
| `storage.create(name, cb)`                  | Creates a schema. Not an error if it exists                              |
| `storage.get(name)`                         | Schema object, synchronous, does not check that it exists                |
| `storage.list(cb)`                          | Array of schema objects                                                  |
| `schema.create(name, cb)`                   | Creates an empty timeline. Keeps the data if it exists                   |
| `schema.get(name)`                          | Timeline object, synchronous, does not check that it exists              |
| `schema.list(cb)`                           | Array of timeline objects                                                |
| `schema.remove(name, cb)`                   | Deletes a timeline                                                       |
| `timeline.add(value, cb)`                   | Appends a record with the current time                                   |
| `timeline.add(time, value, cb)`             | Appends a record with the given time in milliseconds                     |
| `timeline.next(cb)`                         | Next `{ time, value }` with a Buffer value, or `undefined` at the end    |
| `timeline.nextString(cb)`                   | The same with a string value                                             |
| `timeline.nextNumber(cb)`                   | The same with a number value                                             |
| `timeline.reset()`                          | Returns to the beginning and drops the loaded data, synchronous          |
| `timeline.copy(name, cb)`                   | Copies to a timeline in the same schema, overwriting it                  |
| `timeline.concatenate(name, cb)`            | Appends all records to the end of another timeline in the same schema    |
| `timeline.rename(name, cb)`                 | Renames within the schema. Use the timeline object from the callback     |
| `timeline.truncate(cb)`                     | Deletes all records, keeps the file                                      |
| `timeline.unlink(cb)`                       | Deletes the file                                                         |

### HTTP API v1.x

Supported, but not recommended for new projects. The endpoints below are the ones used by the public client libraries. POST parameters are form-encoded.

| Method and path              | Parameters                            |
|------------------------------|---------------------------------------|
| `GET /storage/list`          | None                                  |
| `POST /storage/create`       | `schema`                              |
| `GET /schema/list`           | `schema`                              |
| `POST /schema/create`        | `schema`, `timeLine`                  |
| `POST /timeline/add/number`  | `schema`, `timeLine`, `value`, `time` (optional) |
| `POST /timeline/add/string`  | `schema`, `timeLine`, `value`, `time` (optional) |
| `GET /timeline/all/numbers`  | `schema`, `timeLine`                  |
| `GET /timeline/all/strings`  | `schema`, `timeLine`                  |

The parameter is `timeLine`, with a capital `L`. The `all` endpoints return a JSON array of records with a `value` field.

### HTTP API v2.x

The public Python client reads from a v2.x server with a single endpoint:

```
GET {uri}?format=number|string&schema={schema}&timeLine={timeline}
```

It has no v2.x request for adding records. Ask the maintainers for the write API instead of guessing it. Avoid the REST API for more than 1,000,000 records per transfer.

## Usage examples

### Write (engine)

```javascript
// write.js
const fs = require('fs');
const { Storage } = require('nodejs-storage-timeline');

fs.mkdirSync('./data', { recursive: true });
const storage = new Storage('./data');

function fail(error) {
  console.error(error);
  process.exitCode = 1;
}

storage.create('sensors', function (error) {
  if (error) return fail(error);
  const schema = storage.get('sensors');

  schema.create('temperature', function (error) {
    if (error) return fail(error);
    const timeline = schema.get('temperature');

    // Numbers are integers, so store 21.5 °C as 2150 hundredths.
    // Start each add() only after the previous one has called back.
    timeline.add(1633046400000, 2150, function (error) {
      if (error) return fail(error);
      timeline.add(1633050000000, 2175, function (error) {
        if (error) return fail(error);
      });
    });
  });
});
```

### Read (engine)

```javascript
// read.js
const { Storage } = require('nodejs-storage-timeline');

const timeline = new Storage('./data').get('sensors').get('temperature');

(function read() {
  timeline.nextNumber(function (error, item) {
    if (error) {
      console.error(error);
      return;
    }
    if (!item) return; // No more records
    console.log(new Date(item.time).toISOString(), item.value / 100);
    read();
  });
})();
```

### Python client

```python
import os
from storage_timeline_client import Storage

storage = Storage(os.environ["STORAGE_TIMELINE_URI"])  # Must end with "/" for API v1.x
timeline = storage.schema("sensors").time_line("temperature")

timeline.add_number(2150)
for item in timeline.all_numbers():
    print(item["value"])
```

### Shell

```bash
curl --data-urlencode 'schema=sensors' --data-urlencode 'timeLine=temperature' \
     --data-urlencode 'value=2150' "$STORAGE_TIMELINE_URI/timeline/add/number"
```

## Testing / verification

Integration works when:

- [ ] `node write.js && node read.js` prints `2021-10-01T00:00:00.000Z 21.5` and `2021-10-01T01:00:00.000Z 21.75`.
- [ ] `data/sensors/temperature` is exactly 48 bytes long: two number records of 24 bytes.
- [ ] A new reader or writer in another language reproduces the bytes of the `42` example above.

The engine tests run from a clone of its repository:

```bash
npm install && mkdir -p files && npx nodeunit tests/schema.js tests/storage.js tests/timeline.js
```

`tests/encoding.js` fails on Node.js 22, because it copies a timeline immediately after `add()`. See the first pitfall.

## Constraints & pitfalls

**Engine**

1. **`add()` calls back before the data is guaranteed to be on disk.** A file operation started immediately after it, such as `copy()`, can miss the last record.
2. **Parallel `add()` calls are stored out of order.** Wait for the callback before the next `add()`, and use one writer per timeline. This is critical for lifelines.
3. **Fractions are lost silently.** `1.5` is stored as `1`, and `NaN` as `0`. Scale the number, or store a string or JSON.
4. **Integers beyond ±(2^53 − 1)** cannot be read back with `nextNumber()`.
5. **Booleans are not supported.** `add(true, cb)` stores nothing and never calls back.
6. **Records are not sorted by time.** They stay in the order they were added.
7. **The first read loads the whole file into memory.** Records added later stay invisible to that timeline object until `reset()`. Split large data into several timelines, for example by month.
8. **The engine uses the deprecated `Buffer()` constructor.** Node.js 22 prints a warning, but it works.

**Clients**

1. **The server address differs.** The Python client needs a trailing `/` for API v1.x. The Node.js client and the shell client need an address without it.
2. **The Node.js client callbacks receive only the response body**, with no error argument. A failed connection throws an exception inside the client.
3. **The Python and shell clients do not encode names in GET requests**, and the shell client does not encode values. Use simple names, or encode them yourself.

## Security & trust boundaries

- **The Python and shell clients do not verify TLS certificates.** Do not use them over untrusted networks.
- **The clients send no credentials.** Do not expose a server to the internet without access control in front of it.
- **Never pass unchecked user input as a schema or timeline name.** A name such as `../other` escapes the storage root. Allow only a fixed set of characters.
- **Data is not encrypted.** Append-only data is hard to erase, so do not store secrets, and plan ahead for personal data.

## Versioning

- The documents have version 1.1. The repositories have no tagged releases, so pin a dependency to a commit: `git+https://github.com/vitche/nodejs-storage-timeline.git#<commit>`.
- Files have no format version field. A reader cannot detect a different format, so any change to the binary format is a breaking change.
- API v1.x was used from 2015 to 2022. API v2.x is its successor, with a different URL structure.

## Decision records

- **Plain files and directories:** a database can be copied, backed up and inspected with ordinary tools.
- **Append-only records:** history is preserved, and writing is simple.
- **Graph and Lifeline are JSON conventions:** they work with every existing engine and client without changes to the binary format.
- **Not called "NoSQL":** the term is misleading. Do not use it to describe the database.

## Rules for code generation

1. Use only the calls and endpoints listed here. If something is missing, say so instead of inventing it.
2. Chain the `add()` calls. Never run them in parallel for the same timeline.
3. Never store a fractional number as a number.
4. Do not rewrite timeline files to change a record. Add a new record.
5. Call an object history a *lifeline* and its records *deltas*, and follow the Lifeline rules above.

## Using this corpus in your project

```bash
mkdir -p .corpora
curl -fsSL https://raw.githubusercontent.com/vitche/documentation-storage-timeline/main/corpus.md \
     -o .corpora/vitche-storage-timeline.md
```

## Further reading

Optional, for the full details:

- [format.md](https://github.com/vitche/documentation-storage-timeline/blob/main/format.md): the data format
- [graph.md](https://github.com/vitche/documentation-storage-timeline/blob/main/graph.md): `Storage.Timeline.Graph`
- [lifeline.md](https://github.com/vitche/documentation-storage-timeline/blob/main/lifeline.md): `Storage.Timeline.Lifeline`, with reference functions
- [lifeline-uml.md](https://github.com/vitche/documentation-storage-timeline/blob/main/lifeline-uml.md): comparison with UML lifelines
