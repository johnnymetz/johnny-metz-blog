---
title: 'When to Use ClickHouse''s "Very Risky" Fire-and-Forget Inserts'
date: 2027-02-01T12:00:00-08:00
draft: true
ShowToc: true
tags:
  - ClickHouse
  - Python
  - Performance
summary: "ClickHouse's docs call fire-and-forget inserts very risky. We send 5 million a day. Here's why, and how to tell if they're right for you."
cover:
  image: 'covers/clickhouse-fully-async.png'
---

Every few minutes, our browser extension tells our API it's still running. We use those heartbeats to understand how people use our product. They add up to about 5 million ClickHouse inserts a day, one row at a time.

Those inserts use ClickHouse's "fire-and-forget" mode, which the [docs](https://clickhouse.com/docs/concepts/features/operations/insert/asyncinserts) call "very risky". The warning is fair, but for this workload it's the right choice. Here's how my team got there, and how to tell if it's right for you.

## Why ClickHouse

We used to send heartbeats to an analytics tool, which got expensive. When we decided to store them ourselves, we chose ClickHouse over Postgres. Heartbeats arrive constantly and are never updated, which is exactly what ClickHouse is built for.

The catch is that ClickHouse wants big batches, and each browser sends one row. [Async inserts](https://clickhouse.com/docs/concepts/features/operations/insert/asyncinserts) bridge the gap: ClickHouse collects small inserts in an in-memory buffer, then writes them to storage as one batch. They've been [on by default](https://clickhouse.com/blog/clickhouse-release-26-03#async-insert-by-default) since ClickHouse 26.3, and each insert waits until its batch is written, so that's what we started with.

## The Problem: Every Insert Waited

p95 latency on the heartbeat endpoint hit 1.1 seconds, and almost all of it was waiting on ClickHouse. No user noticed, because heartbeats run in the background. But every open request ties up one of our web workers, so we were paying for capacity that just sat and waited.

Why so long? ClickHouse adjusts how long it collects rows based on your traffic. You might expect steady traffic to fill batches faster and shorten the wait. In a local test with ClickHouse Cloud's one-second limit, it did the opposite:

| Inserts per second | Median wait |
| ------------------ | ----------- |
| 1                  | 60 ms       |
| 5                  | 60 ms       |
| 25                 | 530 ms      |
| 50                 | 530 ms      |

When inserts keep arriving, ClickHouse holds the batch open longer to collect more of them. That's great for efficiency, but not for a request that's waiting on the result.

## The Fix: Fire and Forget

The `wait_for_async_insert` setting controls the [return mode](https://clickhouse.com/docs/concepts/features/operations/insert/asyncinserts#choosing-a-return-mode), which is when ClickHouse replies to an insert. With `1`, the default, it replies after the batch is written to storage. With `0`, or fire-and-forget, it replies as soon as the row is in the buffer. You can set it per insert, so we changed it only for heartbeats:

```diff
 client.insert(
     "user_heartbeats",
     [[user_id, now]],
     column_names=["user_id", "heartbeat_at"],
+    settings={"wait_for_async_insert": 0},
 )
```

Before 26.3, you also need to set `async_insert` to `1`. Otherwise, `wait_for_async_insert` does nothing.

ClickHouse still writes the rows in batches, but our API no longer waits for them. p95 latency dropped from 1.1 seconds to about 150 ms.

## Fixing the ClickHouse Docs

While debugging this, I noticed the ClickHouse docs had it backwards: they said frequent inserts shorten the wait. So I read the source code, reproduced the behavior, and [got a fix merged](https://github.com/ClickHouse/ClickHouse/pull/129403). A ClickHouse engineer helped sharpen the wording, and [the docs](https://clickhouse.com/docs/concepts/features/operations/insert/asyncinserts#adaptive-async-inserts) now get it right:

> Steady, frequent inserts push [the timeout] toward the maximum, so [...] each insert waits longer

## What About the Risk?

The docs recommend against this setting, and their reasons are good ones. Here's how each applies to us:

- **You can lose data.** If ClickHouse crashes, the rows still in the buffer are gone. Whether that's OK is really a product question: would a few missing heartbeats change what we learn about how people use our product? They wouldn't, because each browser sends them all day.
- **Your code won't see errors.** A write can fail after ClickHouse has already said OK. ClickHouse counts these failures as `FailedAsyncInsertQuery` and logs the details in `system.asynchronous_insert_log`, so we alert on them. The docs show [how to find them](https://clickhouse.com/docs/resources/support-center/knowledge-base/troubleshooting/troubleshoot-async-inserts).
- **You can overload ClickHouse.** A script inserting in a loop speeds up when it stops waiting. Heartbeats don't, because each browser sends them on its own schedule.

Over six weeks of logs, ClickHouse recorded 183 million heartbeat inserts and no failed writes.

## When to Use It

Use fire-and-forget inserts when all three are true:

1. Losing a few rows doesn't change the decisions you make with the data.
2. Waiting is costing you something.
3. You alert on failed writes.

Otherwise, keep the default. We do for our other activity data, where every row matters.
