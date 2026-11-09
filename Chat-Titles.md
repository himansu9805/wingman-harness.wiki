# Chat Titles

Implementation: [PR #40](https://github.com/himansu9805/wingman-harness/pull/40), closing [issue #29](https://github.com/himansu9805/wingman-harness/issues/29). Until it merges, use branch `feat/29-chat-titles`.

The NestJS backend creates a concise title from the first user query. It immediately saves the existing readable fallback (up to 80 Unicode codepoints), then generates a title in the background using the configured fast model after the first response or approval pause is published. This avoids competing with the agent’s initial inference on that shared model. Message acceptance, tool approvals and the agent's final reply do not wait for title generation.

## Model and limits

The title helper borrows the runtime's shared fast model (`FAST_MODEL_BASE_URL`, `FAST_MODEL_NAME`, `FAST_MODEL_API_KEY`). It invokes that model directly with no tools and never starts an agent graph. Its system instructions request one plain-text title in the query's language, with at most eight words. The query is serialized as untrusted JSON data and bounded to its first 2,000 Unicode codepoints. Unexpected model tool requests are discarded.

Generated titles are trimmed, bounded to 60 Unicode codepoints, persisted and rendered as plain text. Empty, multiline and fenced-code responses leave the fallback unchanged. Background generation has a 10-second deadline. The server aborts waiting on timeout or shutdown even if a generator ignores cancellation; a late response does not update the catalogue.

This adds one logical fast-model generation attempt per new chat with a first query. Provider pricing and the shared model client's retry behavior determine its cost. The application does not retry failed title jobs, and the generation deadline bounds their waiting time. Title generation is separate background metadata work; agent-turn run metadata does not include its token usage. There is no new model credential or title-specific environment variable.

## Persistence and races

The first message atomically saves its fallback and claims a UUID title-generation identity on the thread row. Concurrent sends, follow-up messages and approval resumes do not claim another job or overwrite the established title. A crash, timeout or model failure leaves the persisted fallback; title jobs are not automatically retried after restart. Existing chats with titles are not renamed retroactively. Scheduled delivery retains its existing prompt-based title behavior.

The generated title and its `thread_title` journal event commit in a single Postgres statement. If event insertion fails, the title and event sequence roll back together. Completion requires the matching generation identity and a non-deleting thread. Deletion cancels the local title job; an old result cannot update a recreated thread with the same ID. Title changes do not update the conversation's activity timestamp or reorder it as if a user sent another message.

## Client notification

The existing persistent `/threads/:threadId/events` stream emits:

```text
event: thread_title
data: {"type":"thread_title","title":"Inspect Docker containers","runId":"<original-run-id>","createdAt":"<timestamp>"}
```

Normal SSE IDs remain `<threadId>:<sequence>`. The event can arrive before or after `done`, or while the turn is paused for approval. It updates catalogue/header text without changing turn status, pending approvals or chat activity. Replays are idempotent. The selected chat updates immediately; other chats receive persisted titles through the existing catalogue refresh. Generated titles remain authoritative over an older in-flight catalogue response. Refreshing or opening the chat again reads the persisted title.

## Verification

Service-free tests cover first-message claims, background independence, duplicate attempts, Unicode bounds, empty/multiline output, model failure, timeout, cancellation, shutdown and untrusted query handling. HTTP tests verify the final agent response can complete before a delayed title, and a follow-up does not trigger another job. Web tests verify late title notifications preserve completed and approval-paused turns and survive stale catalogue responses. The isolated Postgres suite verifies concurrent claims, one winning completion, atomic title/event rollback, reconnect behavior and stale completion after deletion/recreation.

Bruno's Events and Replay events requests describe the new notification. No message/resume request payload changes are required.
