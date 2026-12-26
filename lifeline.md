## `Storage.Timeline.Lifeline` data format

**Storage.Timeline.Lifeline** stores the history of a single object in an ordinary timeline. Each record is a **delta**: the difference between two consecutive states of the object, written as a JSON object and bound to a timestamp. Replaying the deltas gives the state of the object.

In a timeline of objects, each record is an object. In a lifeline, all the records together are one object.

It is a convention on top of the [`Storage.Timeline` data format](./format.md), not a separate file format: any tool that reads string timelines can read a lifeline.

The name comes from UML. See [lifeline-uml.md](./lifeline-uml.md) for how the two concepts correspond.

The words **must**, **must not** and **should** mark the requirements for every project that reads or writes lifelines.

### Terminology

| Term     | Meaning                                                               |
|----------|-----------------------------------------------------------------------|
| Lifeline | A timeline that holds the history of exactly one object               |
| Delta    | One record of a lifeline: the change from the previous state          |
| State    | The object that results from applying the deltas up to a given moment |
| Replay   | Applying the deltas in order, starting from the empty object `{}`     |

### One object, one timeline

```
storage_root/
├── pumps/          <-- Schema: a class of objects
│   ├── pump_17     <-- Lifeline of one object
│   └── pump_18     <-- Lifeline of another object
```

1. A lifeline **must** describe exactly one object.
2. The timeline name **must** be the identifier of that object, unique within the schema and valid as a file name.
3. A delta **should not** repeat the identifier, because the timeline name already provides it.
4. A lifeline **must not** contain any records other than deltas.

### Delta object

A delta is a [JSON Merge Patch (RFC 7396)](https://www.rfc-editor.org/rfc/rfc7396) whose top level is a JSON object. It contains only the fields that change:

```json
{ "status": "on", "motor": { "rpm": 900 } }
```

| Field value in the delta        | Effect on the state                                     |
|---------------------------------|---------------------------------------------------------|
| String, number, boolean or array | Sets the field, replacing the previous value           |
| Object                          | Is merged into the field recursively by the same rules  |
| `null`                          | Removes the field                                       |
| Field is absent                 | Leaves the field unchanged                              |

This has two consequences:

- **A state cannot hold `null` as a field value**, because `null` means removal. Represent a missing value by the absence of the field.
- **Arrays are replaced as a whole.** To change the elements of a collection separately, store it as an object keyed by element identifier.

The first delta is the difference from the empty object, so it contains the initial state. It needs no special record type.

### Binary representation

The delta is stored as a UTF-8 string value:

```
┌──────────────┬───────────┬─────────────────┐
│ Payload size │ Timestamp │ {"status":"on"} │
│   8 bytes    │  8 bytes  │    15 bytes     │
└──────────────┴───────────┴─────────────────┘
```

The timestamp is the moment when the change took effect.

### Order of deltas

A delta makes sense only relative to the state before it, so the order is part of the data:

1. A writer **must** add deltas in time order: a timestamp **must not** be lower than the one before it. The engine does not check this.
2. A reader **must** apply deltas in the order they are stored. This also defines the result for deltas with equal timestamps.
3. Existing deltas **must not** be changed, removed or reordered. To correct a mistake, add a new delta.
4. A lifeline **should** have one writer at a time, because each delta is calculated from the latest state.
5. A writer **must** wait for the callback of each `add()` before calling the next one. The engine can store parallel calls in a different order.

### Evolution over time

The lifeline `pumps/pump_17`:

| Timestamp       | Time (UTC)       | Delta                           | State after the replay            |
|-----------------|------------------|---------------------------------|-----------------------------------|
| `1633046400000` | 2021-10-01 00:00 | `{"name":"Pump","status":"off"}` | `{"name":"Pump","status":"off"}` |
| `1633050000000` | 2021-10-01 01:00 | `{"status":"on"}`               | `{"name":"Pump","status":"on"}`   |
| `1633053600000` | 2021-10-01 02:00 | `{"status":null,"rpm":900}`     | `{"name":"Pump","rpm":900}`       |

The state at a moment includes every delta whose timestamp is lower than or equal to that moment. Before the first delta, the object does not exist.

The format does not define how to mark the object itself as deleted. If your project needs this, use an ordinary field, such as `"deleted": true`.

### Applying a delta

```javascript
function isObject(value) {
  return value !== null && typeof value === 'object' && !Array.isArray(value);
}

function applyDelta(state, delta) {
  if (!isObject(delta)) {
    return delta;
  }
  const result = isObject(state) ? { ...state } : {};
  for (const key of Object.keys(delta)) {
    if (delta[key] === null) {
      delete result[key];
    } else {
      result[key] = applyDelta(result[key], delta[key]);
    }
  }
  return result;
}
```

### Reading the state at a point in time

```javascript
function stateAt(timeline, moment, callback) {
  let state; // Stays undefined if the object does not exist yet

  timeline.reset();
  (function read() {
    timeline.nextString(function (error, item) {
      if (error) {
        callback(error);
        return;
      }
      if (!item || item.time > moment) {
        callback(undefined, state);
        return;
      }
      state = applyDelta(state, JSON.parse(item.value));
      read();
    });
  })();
}
```

Pass `Infinity` as the moment to get the latest state.

### Writing a change

The writer compares the previous state with the new one and adds the difference:

```javascript
function createDelta(before, after) {
  const delta = {};
  for (const key of Object.keys(before)) {
    if (!(key in after)) {
      delta[key] = null;
    }
  }
  for (const key of Object.keys(after)) {
    if (isObject(before[key]) && isObject(after[key])) {
      const nested = createDelta(before[key], after[key]);
      if (Object.keys(nested).length > 0) {
        delta[key] = nested;
      }
    } else if (JSON.stringify(before[key]) !== JSON.stringify(after[key])) {
      delta[key] = after[key];
    }
  }
  return delta;
}

const delta = createDelta({ name: 'Pump', status: 'off' }, { name: 'Pump', status: 'on' });
// { status: 'on' }

timeline.add(delta, function (error) {
  if (error) {
    console.error('Failed to add the delta:', error);
  }
});
```

For a new object, use `{}` as the previous state. If nothing has changed, the delta is empty and **should not** be added.

### File operations

Some [timeline operations](./format.md#file-operations) have a special meaning for lifelines:

| Operation     | Effect on a lifeline                                                                            |
|---------------|-------------------------------------------------------------------------------------------------|
| `copy`        | Creates another object with the same history                                                    |
| `rename`      | Changes the identifier of the object                                                            |
| `concatenate` | **Must not** be used to join the lifelines of different objects: it would mix them into one state |
| `truncate`    | Erases the history, and the object no longer exists                                             |

### Use cases

- Device and equipment state
- Configuration changes and audit
- User profiles and documents with a version history
- Restoring an object as it was at a given moment
