## `Storage.Timeline.Lifeline` and UML lifelines

The name **Storage.Timeline.Lifeline** comes from UML, where a **lifeline** represents an individual participant in an interaction. This document explains what the two concepts share and where they differ.

It is an explanation, not a part of the standard. The requirements are defined in [lifeline.md](./lifeline.md). The UML terms are those of the Interactions clause of [UML 2.5.1](https://www.omg.org/spec/UML/2.5.1/).

### The shared idea

Both lifelines follow **one participant** through **an ordered sequence of occurrences**.

The difference is in what they are for. A UML lifeline is part of a model: it describes how a participant takes part in an interaction. A `Storage.Timeline` lifeline is data: it records how the state of an object actually changed.

### The same object in both notations

The lifeline `pumps/pump_17` from [lifeline.md](./lifeline.md) contains three deltas:

| Time (UTC)       | Delta                            |
|------------------|----------------------------------|
| 2021-10-01 00:00 | `{"name":"Pump","status":"off"}` |
| 2021-10-01 01:00 | `{"status":"on"}`                |
| 2021-10-01 02:00 | `{"status":null,"rpm":900}`      |

A UML sequence diagram of an interaction that could have produced them:

```mermaid
sequenceDiagram
    participant C as controller
    create participant P as pump_17 : Pump
    C->>P: create
    Note over P: name = Pump, status = off
    C->>P: turnOn()
    Note over P: name = Pump, status = on
    C->>P: setSpeed(900)
    Note over P: name = Pump, rpm = 900
```

Time runs down the page in the diagram and from the beginning to the end of the file in the timeline.

The `controller` and the messages are **not** in the stored lifeline. They were added here for illustration: the deltas show that the status changed, but not who changed it or why.

### Correspondence

| UML                                                  | `Storage.Timeline.Lifeline`         | Match   |
|------------------------------------------------------|-------------------------------------|---------|
| Lifeline: one participant                            | One timeline file: one object       | Close   |
| Lifeline head, `pump_17 : Pump`                      | Timeline name and schema, `pumps/pump_17` | Close |
| Order of occurrences along the lifeline              | Order of deltas in the file         | Close   |
| Creation of the participant                          | First delta                         | Close   |
| Occurrence on the lifeline                           | Delta                               | Partial |
| State invariant                                      | State after the replay              | Partial |
| Destruction occurrence, drawn as an X                | Not defined by the format           | None    |
| Message                                              | Not stored                          | None    |
| Execution specification, or activation bar           | Not stored                          | None    |

The partial matches need an explanation:

- **Occurrence and delta.** UML occurrences include sending and receiving messages, whether or not they change anything. A delta exists only when the state changes. One received message can therefore produce one delta or none.
- **State invariant and state.** A state invariant is a condition that the participant is expected to satisfy at that point of the interaction. A replayed state is the recorded value itself, which can be used to check such a condition.

### Main differences

| Question                | UML lifeline                                             | `Storage.Timeline.Lifeline`                   |
|-------------------------|----------------------------------------------------------|-----------------------------------------------|
| What is it?             | An element of a model                                    | Recorded data                                 |
| What does it show?      | Participation in an interaction                          | Changes of the state                          |
| What does it cover?     | One interaction                                          | The whole recorded history of the object      |
| How is time expressed?  | As order; exact times only if the model adds them        | As order, with a timestamp in every delta     |
| Does it stand alone?    | Usually shown with other lifelines and their messages    | Yes, it is complete without other lifelines   |

### The closest UML view: the timing diagram

A sequence diagram focuses on messages. A UML **timing diagram** focuses on how the state of a lifeline changes along a time axis, so it is closer to what is stored. The `status` field of `pump_17`:

```
status
                          ┌─────────────┐
  on                      │             │
                          │             │
  off       ──────────────┘             │
                                        │
  (absent)                              └─────────────
            ┼─────────────┼─────────────┼─────────────> time (UTC)
            00:00         01:00         02:00
```

A timing diagram of any field can be drawn from a lifeline alone: replay the deltas and plot the value of the field after each one.

### Drawing a sequence diagram from stored lifelines

Several lifelines can be placed side by side and aligned by their timestamps:

| Element of the diagram        | Source                                                   |
|-------------------------------|----------------------------------------------------------|
| Participants                  | Timeline names                                           |
| Creation of each participant  | Timestamp of the first delta                             |
| State notes                   | Replayed states                                          |
| Messages and activation bars  | **Not available**: they need an additional source        |

Two changes with close timestamps do not prove that one object caused the other to change.

If a project needs the messages, it should store them in a separate timeline. They must not be put into the lifeline, because every field of a delta becomes a part of the object state.

### Summary

A `Storage.Timeline` lifeline keeps the UML idea of one participant and its ordered life. It leaves out the communication between participants, and adds exact timestamps and a state that can be restored for any moment.
