## `Storage.Timeline.Graph` data format

**Storage.Timeline.Graph** stores a graph that changes over time in an ordinary timeline. Each record is one edge, written as a JSON object and bound to a timestamp.

It is a convention on top of the [`Storage.Timeline` data format](./format.md), not a separate file format: any tool that reads string timelines can read a graph.

### Edge object

```json
{ "s": "A", "t": "B", "w": 1.5 }
```

| Field | Type             | Meaning                                                   |
|-------|------------------|-----------------------------------------------------------|
| `s`   | String or number | Source node identifier                                    |
| `t`   | String or number | Target node identifier                                    |
| `w`   | Number           | Edge weight: strength, distance or another numeric property |

All three fields are required. Weights can be fractional, because the edge is stored as JSON text and not as a `Storage.Timeline` number.

An edge can carry additional fields:

```json
{
  "s": "A",
  "t": "B",
  "w": 1.5,
  "type": "friendship",
  "directed": true
}
```

### Binary representation

The edge is stored as a UTF-8 string value:

```
┌──────────────┬───────────┬───────────────────────────┐
│ Payload size │ Timestamp │ {"s":"A","t":"B","w":1.5} │
│   8 bytes    │  8 bytes  │         25 bytes          │
└──────────────┴───────────┴───────────────────────────┘
```

### Evolution over time

Records are only appended. To change an edge, add it again with a new weight:

| Timestamp       | Time (UTC)       | Edge                        | Effect                      |
|-----------------|------------------|-----------------------------|-----------------------------|
| `1633046400000` | 2021-10-01 00:00 | `{"s":"A","t":"B","w":1.0}` | Adds A → B                  |
| `1633050000000` | 2021-10-01 01:00 | `{"s":"B","t":"C","w":2.0}` | Adds B → C                  |
| `1633053600000` | 2021-10-01 02:00 | `{"s":"A","t":"B","w":1.5}` | Changes the weight of A → B |

The format does not define how to mark an edge as removed. If your graph needs removals, agree on a marker between the writer and the readers.

### Writing an edge

```javascript
timeline.add({ s: 'A', t: 'B', w: 1.5 }, function (error) {
  if (error) {
    console.error('Failed to add the edge:', error);
  }
});
```

The engine converts objects to JSON itself.

### Reading the graph at a point in time

Read the timeline from the beginning, skip the edges newer than the requested moment, and keep the latest version of each source and target pair:

```javascript
function graphAt(timeline, moment, callback) {
  const edges = new Map();

  timeline.reset();
  (function read() {
    timeline.nextString(function (error, item) {
      if (error) {
        callback(error);
        return;
      }
      if (!item) {
        // No more records
        callback(undefined, Array.from(edges.values(), (entry) => entry.edge));
        return;
      }
      if (item.time <= moment) {
        const edge = JSON.parse(item.value);
        const key = JSON.stringify([edge.s, edge.t]);
        const known = edges.get(key);
        if (!known || known.time <= item.time) {
          edges.set(key, { time: item.time, edge: edge });
        }
      }
      read();
    });
  })();
}
```

For the timeline above, the graph at `1633050000000` is A → B (1.0) and B → C (2.0). An hour later, the weight of A → B is 1.5.

This example treats A → B and B → A as different edges. For an undirected graph, sort the two identifiers before building the key.

### Use cases

- Social network evolution
- Network traffic between hosts
- Financial transactions between accounts
- Infrastructure and software dependencies
