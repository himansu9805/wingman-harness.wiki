# Memory

Wingman keeps long-term facts in `memory.lbug`, an embedded [LadybugDB](https://ladybugdb.com) graph database in `WINGMAN_HOME`. Memory is global: something remembered in one conversation is available in every other one, in both the CLI and the API.

Conversation history is separate. It lives in the checkpointer, per thread (see [Architecture](Architecture#state-and-storage)).

## The graph

```text
(Entity {name, type, notes}) -[RELATES_TO {relation}]-> (Entity)
```

| Entity type | Used for |
| --- | --- |
| `person` | The user and people they mention |
| `project` | Things they work on |
| `topic` | Subjects |
| `fact` | Short phrases such as preferences, e.g. "dark mode" |
| `conversation` | Summaries saved with `log_conversation` |

For example, "I work on Wingman Harness" becomes:

```text
(User:person) -[works_on]-> (Wingman Harness:project)
```

## Tools

| Tool | What it does |
| --- | --- |
| `remember` | Saves one fact as subject → relation → object, creating or updating both entities. |
| `recall_memory` | Returns an entity's notes and every relation to and from it. |
| `log_conversation` | Saves a short conversation summary, linked to the entities it was about. |

The system prompt includes an index of every entity name and type, rebuilt before each model call. The agent uses it to recall the right names, so new memories are available immediately, even mid-conversation.

The CLI shows 🧠 and the API sends a `memory` event when a memory tool runs.

## Inspecting memory

Install the [Ladybug CLI](https://docs.ladybugdb.com/client-apis/cli) (`brew install lbug` on macOS) and open the database read-only:

```bash
lbug memory.lbug -r
```

```cypher
// Every entity
MATCH (e:Entity) RETURN e.name, e.type, e.notes;

// Every fact
MATCH (a:Entity)-[r:RELATES_TO]->(b:Entity) RETURN a.name, r.relation, b.name;

// Everything about one name
MATCH (e:Entity {name: 'User'})-[r:RELATES_TO]-(o) RETURN e.name, r.relation, o.name;
```

Stop Wingman before opening the database for writing.

## Backup and reset

- **Back up:** stop Wingman and copy `memory.lbug`.
- **Reset:** stop Wingman and delete `memory.lbug` and `memory.lbug.wal`. A new, empty database is created on the next start.

> **Unclean shutdown.** If the process is killed (for example `kill -9`), the next start may report `memory.lbug.wal does not match the current database`. Delete `memory.lbug.wal` and restart. Only the last uncommitted write is lost.
