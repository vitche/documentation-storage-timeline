## `Storage.Timeline` data format

How **Storage.Timeline** lays out data on disk: the directory hierarchy and the binary format of timeline files.
The behavior described here is that of the [Node.js engine](https://github.com/vitche/nodejs-storage-timeline).

### Directory hierarchy

A database is a directory tree with three levels:

```
storage_root/
├── schema_1/
│   ├── timeline_1
│   ├── timeline_2
│   └── ...
├── schema_2/
│   ├── timeline_3
│   ├── timeline_4
│   └── ...
└── ...
```

| Level    | On disk                    | Purpose                              |
|----------|----------------------------|--------------------------------------|
| Storage  | Root directory             | Holds the whole database             |
| Schema   | Subdirectory of the root   | Groups related timelines             |
| Timeline | File in a schema directory | Holds a sequence of timestamped records |

There are no index or metadata files. Copying the root directory copies the database.

```javascript
const { Storage } = require('nodejs-storage-timeline');

const storage = new Storage('/path/to/storage_root'); // The directory must already exist

storage.create('schema_1', function (error) {
  const schema = storage.get('schema_1');

  schema.create('timeline_1', function (error) {
    const timeline = schema.get('timeline_1');
  });
});
```

Creating a schema or a timeline that already exists is not an error, and the existing data is kept.

### Record structure

A timeline file is a plain sequence of records, with no file header and no separators:

```
┌──────────────┬───────────┬───────────────────┐
│ Payload size │ Timestamp │       Value       │
│   8 bytes    │  8 bytes  │  variable length  │
└──────────────┴───────────┴───────────────────┘
```

| Field        | Type                      | Meaning                                                              |
|--------------|---------------------------|----------------------------------------------------------------------|
| Payload size | Signed 64-bit, big-endian | Bytes that follow this field: 8 for the timestamp plus the value length |
| Timestamp    | Signed 64-bit, big-endian | Unix time in milliseconds                                            |
| Value        | Raw bytes                 | The data itself                                                      |

The next record starts `8 + payload size` bytes after the start of the current one.

Records are kept in the order they were added. The engine does not sort them by timestamp, so when you pass your own timestamps, add the records in time order if your readers depend on it.

### Value encoding

| JavaScript value | Stored as                      | Payload size           | Read with      |
|------------------|--------------------------------|------------------------|----------------|
| Number           | Signed 64-bit integer, big-endian | 16                  | `nextNumber()` |
| String           | UTF-8                          | 8 + length in bytes    | `nextString()` |
| Buffer           | Unchanged                      | 8 + length in bytes    | `next()`       |
| Object or array  | JSON, as a UTF-8 string        | 8 + length in bytes    | `nextString()`, then `JSON.parse()` |

The value type is **not stored** in the record. The reader has to know what a timeline contains and call the matching method.

**Numbers are integers.** The fractional part is dropped on write: `1.5` is stored as `1`. To keep fractions, scale the value (for example, store cents instead of dollars) or store it as a string or JSON. Integers beyond ±(2<sup>53</sup> − 1) cannot be read back with `nextNumber()`.

### Example record

The number `42` at timestamp `1634567890123` (2021-10-18 14:38:10.123 UTC) takes 24 bytes:

```
00 00 00 00 00 00 00 10   Payload size: 16
00 00 01 7c 93 d6 a4 cb   Timestamp:    1634567890123
00 00 00 00 00 00 00 2a   Value:        42
```

### Writing

```javascript
timeline.add('value', callback);                // Current time
timeline.add(1634567890123, 'value', callback); // Explicit time
```

### Reading

A timeline object reads records one by one through an internal cursor:

1. The first read loads the whole file into memory.
2. Each `next()`, `nextString()` or `nextNumber()` call returns one `{ time, value }` item and moves the cursor forward.
3. After the last record, the callback receives no item.
4. `reset()` moves the cursor back to the beginning and drops the loaded data.

Because the file is loaded once, records added after the first read stay invisible to that timeline object until `reset()` is called.

### File operations

| Method                        | Effect                                                                   |
|-------------------------------|--------------------------------------------------------------------------|
| `copy(name, callback)`        | Copies the timeline to `name`, overwriting it if it exists               |
| `concatenate(name, callback)` | Appends this timeline's records to the end of `name`                     |
| `rename(name, callback)`      | Renames the timeline to `name`                                           |
| `truncate(callback)`          | Deletes all records but keeps the file                                   |
| `unlink(callback)`            | Deletes the file                                                         |

The `name` argument always refers to a timeline in the same schema.
