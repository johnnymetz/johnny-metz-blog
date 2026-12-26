---
title: 'When to Use ClickHouse''s "Very Risky" Insert Setting'
date: 2027-02-01T12:00:00-08:00
draft: true
ShowToc: true
tags:
  - ClickHouse
  - Python
  - Performance
summary: "ClickHouse's docs call wait_for_async_insert=0 very risky. We use it for 5 million inserts a day. Here's why, and how to tell if it's right for you."
---

Every few minutes, our browser extension tells our server it's still running. We count those heartbeats to see how many people are active each hour. It adds up to about 5 million ClickHouse inserts a day, one row at a time.

Those inserts use a setting the [ClickHouse docs](https://clickhouse.com/docs/concepts/features/operations/insert/asyncinserts) call "very risky": `wait_for_async_insert=0`. It can lose data, and for this workload it's the right choice. Here's how my team got there, and how to tell if it's right for you.

## Why ClickHouse

We used to send heartbeats to an analytics tool, which got expensive, and kept only a daily summary in Postgres ([which taught us its own lesson]({{< relref "posts/postgresql-failing-insert.md" >}})). When we decided to store every heartbeat ourselves, ClickHouse was the better fit. Heartbeats are only ever added, never updated. One nightly query reads them, and ClickHouse deletes them after a week.

The catch is that ClickHouse wants big batches, and each browser sends one row. [Async inserts](https://clickhouse.com/docs/concepts/features/operations/insert/asyncinserts) bridge the gap: the server collects small inserts in memory and writes them together. By default, each insert waits until its batch is written, so that's how we launched.

## The Problem: Every Insert Waited

p95 latency on the heartbeat endpoint hit 1.1 seconds, and almost all of it was waiting on ClickHouse. No user noticed, because heartbeats run in the background. But every open request ties up a web server, so we were paying for servers to sit and wait.

Why so long? ClickHouse adjusts how long it collects rows based on your traffic. You might expect steady traffic to fill batches faster and shorten the wait. It does the opposite:

| Inserts per second | Median wait |
| ------------------ | ----------- |
| 1                  | 61 ms       |
| 5                  | 61 ms       |
| 10                 | 587 ms      |
| 50                 | 541 ms      |

{{< insert-wait-chart >}}

_Local test on ClickHouse 26.12, using ClickHouse Cloud's 1-second maximum._

When inserts keep arriving, ClickHouse holds the batch open longer to collect more of them. That's great for efficiency, but not for a request that's waiting on the result.

## Fixing the ClickHouse Docs

The ClickHouse docs said the opposite, so I read the source code, reproduced the behavior, and [opened a pull request](https://github.com/ClickHouse/ClickHouse/pull/129403). A ClickHouse engineer helped sharpen the wording, and [the docs now explain it correctly](https://clickhouse.com/docs/concepts/features/operations/insert/asyncinserts#adaptive-async-inserts).

## The Fix: Stop Waiting

One setting tells ClickHouse to reply as soon as the row is in memory:

```python
client.insert(
    "user_heartbeats",
    [[user_id, now]],
    column_names=["user_id", "heartbeat_at"],
    settings={"async_insert": 1, "wait_for_async_insert": 0},
)
```

p95 latency dropped from 1.1 seconds to about 150 ms.

## What About the Risk?

The docs recommend against this setting, and their reasons are good ones. Here's how each applies to us:

- **You can lose data.** If a server crashes, the rows in its memory are gone. But we count distinct users per hour, and each one sends about 35 heartbeats an hour. We only need one.
- **Your code won't see errors.** A write can fail after ClickHouse has already said OK. ClickHouse logs these failures, so we alert on them. The docs show [how to find them](https://clickhouse.com/docs/resources/support-center/knowledge-base/troubleshooting/troubleshoot-async-inserts).
- **You can overload the server.** A script inserting in a loop speeds up when it stops waiting. Heartbeats don't, because each browser sends them on its own schedule.

Over six weeks of logs, ClickHouse recorded 183 million heartbeat inserts and no failed writes. A crash wouldn't show up there, so I can't promise we've never lost a row. We just know it wouldn't matter.

## When to Use It

Use `wait_for_async_insert=0` when all three are true:

1. Losing a few rows doesn't change the answer.
2. Waiting is costing you something.
3. You alert on failed writes.

Otherwise, keep the default. We do for our other activity data, where every row matters.
