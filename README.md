# Storage.Timeline ~~NoSQL~~ database white-paper
Document version 1.1 by [Andrew](mailto:andrew@fucken.me), 2010 - 2025 (c).

<img src="./storage.timeline.svg" alt="Storage.Timeline" />

## Introduction

**Storage.Timeline** is an OpenSource specialized database for storing time series data from the perspective of:
- storage portability;
- processing performance;
- ability to easily extend the storage stack.

The storage engine has implementations in:
- [Node.js (stable, actively used)](https://github.com/vitche/nodejs-storage-timeline);
- .NET (stable, not used).

The server API has implementations in:
- Node.js, Express.js (API v1.x);
- Node.js in-memory implementation (API v2.x).

The API client library has implementations in:
- [Node.js](https://github.com/vitche/nodejs-storage-timeline-client);
- [Python](https://github.com/vitche/python-storage-timeline-client);
- [BASH](https://github.com/vitche/shell-storage-timeline-client);
- R.

## Road-map
**Year 2010.** 
**Storage.Timeline** database development was started in 2010. 
At the time being there were no databases providing similar functionality. 
The task of storing time series data was solved using other types of databases.
Several brainstorm sessions were performed with Vitche Research Team teammates resulting in an architecture describing many 
data processing principles in general and deriving the **Storage.Timeline** architecture from these principles.

**Apr 10, 2015.** Abandoned the **C# Storage.Timeline engine** implementation for the sake of **Node.js Storage.Timeline engine** implementation.

**August, 2022.**
The **in-memory Node.js Storage.Timeline instance** was constructed and deployed to Google Cloud Platform. 
Started work on replication implementation.

## APIs and protocols

### Storage.Timeline Express.js HTTP API (API v1.x)
This API version was used from 2015 till 2022.
It is still supported, but not recommended for new projects.

### Storage.Timeline HTTP REST API (API v2.x)
**Storage.Timeline HTTP REST API v2.x** is suitable for most implementations not requiring high performance and high data volumes.

REST APIs are:
- slow;
- easy to integrate due to the REST spread over the years.

You should avoid integrating the REST API for solutions demanding more than **1000000 (1M) records of data transfer at a time**.

### `Storage.Timeline` layers
![Storage.Timeline layers](./layers.svg)

From top to bottom:

1. **Storage** is the root directory of the database.
2. **Schemas** are its subdirectories. Each one groups related timelines.
3. **Timelines** are files inside a schema directory.
4. **Records** are the entries of a timeline file. Each one consists of a payload size, a timestamp and a value.

A record value can be:
- a number (64-bit integer);
- a string (UTF-8);
- a buffer (arbitrary binary data);
- a JSON document (stored as a string);
- a graph edge (stored as a JSON document with the `s`, `t` and `w` fields).

### `Storage.Timeline` data format
[format.md](./format.md)

### `Storage.Timeline.Graph` data format
[graph.md](./graph.md)

### `Storage.Timeline.Lifeline` data format
[lifeline.md](./lifeline.md)

Comparison with UML lifelines: [lifeline-uml.md](./lifeline-uml.md)

## LLM corpus
[corpus.md](./corpus.md) describes the whole project in a single file for LLMs and agents, following the [Code Morphing Manifesto](https://github.com/vitche/code-morphing-manifesto).
To integrate **Storage.Timeline** into your project, save it as `.corpora/vitche-storage-timeline.md`.

## Terminology

**~~NoSQL~~**. 
The term "NoSQL" is avoided due to the misleading nature of this classification.
The topic is well covered in [NoSQL Distilled by Pramod J. Sadalage and Martin Fowler](https://martinfowler.com/books/nosql.html).
Initially, the **Storage.Timeline database** was called the **Storage.Timeline NoSQL database**.
But now we think that it was not more than a tribute to the marketing trend.

## License
[GNU GENERAL PUBLIC LICENSE](https://github.com/vitche/documentation-storage-timeline/blob/main/LICENSE)

