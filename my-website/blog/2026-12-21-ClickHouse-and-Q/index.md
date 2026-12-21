---
slug: Q Is Dead - Someone Forgot to Tell ClickHouse
title: Q Is Dead - Someone Forgot to Tell ClickHouse
authors: [alexander]
hide_table_of_contents: true
tags: [Q, ClickHouse, Q Ecosystem, KDB/Q, PeachQ]
---

Apparently, q is yesterday’s language. Which makes it an odd choice for the CTO of [ClickHouse](https://clickhouse.com) to spend his time implementing. [Alexey Milovidov](https://www.linkedin.com/in/alexey-milovidov-clickhouse/) has opened not one, but two PRs that mark a milestone for the Q ecosystem. One adds an experimental **q dialect, including qSQL**, that compiles supported expressions into ClickHouse queries. The other adds a **KDB table engine** and a **kdb() table function** so ClickHouse can work directly with native kdb+ and KDB-X files, including splayed and partitioned tables. 

![ClickHouse goes Q](./ClickHouse.png)

<!--truncate-->

Go have a look for yourself. The code’s right there. Both PRs are still open and you can find them below

- [q dialect PR](https://github.com/ClickHouse/ClickHouse/pull/131867)
- [KDB table engine PR](https://github.com/ClickHouse/ClickHouse/pull/140426)

![ClickHouse Q Pull Requests](./ClickHouse_PR.png)

## Meanwhile, PeachQ is coming from the other direction

[Ryan Hamilton](https://www.linkedin.com/in/justryanhamilton/), founder of PeachQ, built a prototype that lets you write qSQL against a table stored in ClickHouse. PeachQ translates eligible queries into ClickHouse SQL, ClickHouse does the work, and the result comes back as a `q` table. In Ryan’s test on 100 million synthetic trades, five-minute OHLCV bars for three symbols took **42ms** with pushdown versus **6.4 seconds** when pulling the day’s rows into q. The results matched. Same bars, considerably less data going for a walk. Ryan has put together a detailed walkthrough which you can read [here](https://peachq.org/news/2026/11/20-qsql-on-clickhouse/)

## What this means for a KDB team

**You can move a workload without starting with a rewrite.** Say your firm already runs ClickHouse and wants to put more history there. Start with one research query or one report. Keep writing `xbar`, `wavg`, and `by` in qSQL, push the eligible work to ClickHouse, and compare the result against what your HDB produces today. That makes for a much better first meeting than opening a spreadsheet titled *Queries to rewrite.*

**The semantics are the hard part.** Ask for the opening price and you’re really asking which trade came first. Two trades can share a timestamp, so your tie-breaker matters. Nulls and empty groups matter too. Ryan’s prototype preserves q semantics for the cases it pushes down and keeps queries in q when it can’t safely translate them. That fallback matters for capacity planning too. A query that stays in q can still pull rows over the wire, so check the generated SQL as well as the result.

## What this means for the Q ecosystem

The language and the storage engine are becoming choices teams can make separately. A SQL team could query native KDB history in place if the table-engine work lands. A q team can already experiment with sending analytics to data held in ClickHouse through PeachQ. And the ClickHouse dialect PR explicitly credits PeachQ for design ideas and test cases. That’s an independent q implementation influencing how a major analytical database learns the language. A strange way for q to become irrelevant

## Let’s talk about it in Canary Wharf

On **13 January 2027** I will be hosting the first **DefconQ Q Ecosystem Panel** at **Level 39, Canary Wharf** with Ryan Hamilton and fellow panelists Jacob Loveless, John Estrada, Stephen Taylor and Dr. Paul Bilokon. If you want to hear where the people building the next generation of q tools think this is going, come join us. [**Read the panel announcement and get the event details.**](https://www.defconq.tech/blog/The%20Q%20Ecosystem%20Is%20Getting%20Interesting?utm_source=chatgpt.com)

See you in January

Alex



