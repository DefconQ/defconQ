---
slug: The Return of APL ... and the Q Runtime That Wants to Run Everywhere
title: The Return of APL ... and the Q Runtime That Wants to Run Everywhere
authors: [alexander]
hide_table_of_contents: true
tags: [KDB/Q, xdb, APL, K, m, Q, Q Ecosystem]
---

*Four array languages in one engine, a spreadsheet that speaks q, and a route from a q function to Verilog. Paul Bilokon’s xdb has a rather different idea of what belongs in a database.*

After covering [**L**](https://www.defconq.tech/blog/L%20Has%20Landed%20-%20A%20New%20Runtime%20for%20k%20and%20q%20Enters%20the%20Scene), [**PeachQ**](https://www.defconq.tech/blog/Another%20Peach%20Falls%20Into%20the%20Basket%20-%20PeachQ) and [**Korze**](https://www.defconq.tech/blog/Korze%20-%20Another%20Q%20Is%20Being%20Forged), I thought I had a decent idea of what the next entrant in the Q ecosystem might look like. I hadn’t pencilled in Conway’s Game of Life in APL, a live order-book pipeline and a proof assistant.

Meet [**xdb**](https://xdb.eco), a new runtime for **q** and **k** by [**Paul Bilokon**](https://bilokon.co.uk). Somewhere in a bank, a q process is doing the hard work, a Python service is passing the results around, and a spreadsheet is making the final decision. 

Paul Bilokon, a familiar name in quantitative finance, has a slightly different proposition. What if the spreadsheet could speak q? What if the same engine could speak APL? And while we’re at it, what if a q function could become a circuit?

<!--truncate-->

First, a quick naming point. **xdb** is the product. **m** is its runtime and also the name of its own language. xdb runs **q and k**, the languages of kdb+, and is independently implemented. Compatibility with existing q code is a design goal, and the [public documentation](https://xdb.eco/#arithmetic) describes it as ongoing work.

## A return to APL 

Let's be honest: every KDB/Q developer carries a little APL in their DNA.

[**Ken Iverson**](https://www.defconq.tech/blog/Obituary%20of%20Kenneth%20Iverson%20-%20Celebrating%20His%20Life%20and%20Work) gave us thinking in whole arrays. [Arthur Whitney](https://en.wikipedia.org/wiki/Arthur_Whitney_(computer_scientist)) distilled it into A+, then k, then wrapped k in the friendlier skin we call q. Somewhere along the way the funny symbols were swapped for ASCII words. The ideas stayed. The glyphs didn't.

xdb brings them back. It runs APL alongside k, q and m in the same engine, on the same types and the same data, and you switch language line by line. a) for APL, k) for k, nothing for q:

```
m> t:([] sym:`a`b`a`c`b; px:10 20 11 30 21f; qty:5 3 2 8 1)
m> p:exec px from t
m> a)+/p
92
m> k)+/p
92f
```

Same vector. Three languages. No bridge, no export, no second process. The part that caught my attention is how Paul describes the relationship between APL, k, q and m. They share an engine, types and data. You can move between languages line by line. For a q developer, the practical question is whether you can use the notation that makes a calculation clearest and carry on working with the same values. APL is suddenly something you can reach for in the middle of a session, without starting a separate process or designing a data exchange.

And the APL is the real thing, not a toy: the glyph keyboard, dfns with `⍺` and `⍵`, outer products, reductions. Don't take my word for it, here are the classic one-liners, unchanged:

```
m> a)primes←{(~v∊v∘.×v)/v←1↓⍳⍵} ⋄ primes 60
2 3 5 7 11 13 17 19 23 29 31 37 41 43 47 53 59

m> a)life←{↑1 ⍵∨.∧3 4=+/,¯1 0 1∘.⊖¯1 0 1∘.⌽⊂⍵}
m> a)board←5 5⍴0 0 0 0 0 0 0 1 0 0 0 0 1 0 0 0 0 1 0 0 0 0 0 0 0
m> a)life board
0 0 0 0 0
0 0 0 0 0
0 1 1 1 0
0 0 0 0 0
0 0 0 0 0
```

Yes, that is Conway's Game of Life. In one line. Next to your tickerplant. Open the [**browser demo**](https://xdb.eco/demo/) and look at the examples. One minute you’re looking at an APL implementation of Conway’s Game of Life. The next you’re looking at five-minute VWAP calculated with qSQL and plotted in the same workspace. Those are two separate examples, and they make for a good warm-up. 

The interesting part is the border between the languages. A q function can be called from APL, and q vectors are APL vectors:

```
m> spread:{(max x)-min x}
m> a)spread p
20
m> doubled:2*p
m> a)doubled
20 40 22 60 42
```

My next experiment would be to define a small vector in q, work with it from APL and then use the result in q again. Throw in a shaped array after that. The interesting bit is seeing what survives the language switch.

## m: q, plus objects and reactivity

The fourth language in the engine is m itself. In our conversation, Paul described `m` as **object-oriented and reactive (FRP) out of the box, while staying backward compatible with q**. Every q expression I typed at the m> prompt behaved as q. I haven't seen m's object syntax yet, so I'm not going to guess at it here.

What I can show you is the reactive side, which already ships as a q library. It follows the Sodium model: streams are timed events, cells are values that change over time.

```
// Example taken from the demo page https://xdb.eco/demo/
m> s:.frp.live.source[]
m> total:.frp.live.accum[0;s;+]
m> .frp.live.listen[total;{-1 "total ",string x;}]
m> .frp.live.send[s] each 1 2 3;
total 1
total 3
total 6
```

If you've ever wired .z.ts, .u.upd and a pile of globals together to get a running VWAP, you can see where this is going.

## A bank or hedge fund out of the box

That’s Paul’s line. It’s a bold thing to say to anyone who has spent a Sunday trying to work out why Friday’s data hasn’t made it into the HDB.

Start with the familiar bits. xdb documents historical data sources, live feeds, and a **tickerplant, real-time database and historical database** stack. Its Deribit example takes order-book updates through a Python feed handler into the tickerplant and RDB, writes them to disk at end of day, and exposes them through the HDB. There’s a deterministic offline smoke test for the hand-off. If you’ve spent time with tick, that’s the example I would read first. It shows what gets published, what gets persisted and what the historical process sees after rollover. [Real-time stack Example](https://xdb.eco/#tick).

The bundled data lake builds on partitioned tables and gives you raw, curated and derived data zones. The docs describe partition and column pruning, snapshots, and a kdb+-style layout on disk. From my conversation with Paul: **backtesting, portfolio construction, market making and order management**, all out of the box. The idea is to write the financial components in q and give developers enough pieces to follow data from ingestion through research and into a live workflow. [Data lake example here](https://xdb.eco/#lake) [Data sources and feeds](https://xdb.eco/#data)

## Small, portable, compatible

Paul describes the core runtime as small, embeddable and written in portable **C11.** The same runtime runs on a server or a laptop and, as I found out, in a browser tab. The [browser demo](https://xdb.eco/demo/) is a WebAssembly build: nothing to install, nothing leaves your machine, and it's gone when you close the tab. Every APL and FRP snippet in this post came from that tab. Paul also told me it runs on microcontrollers such as **Arduino**. 

At the other end of the scale, data can live on a GPU, and xdb tracks where each variable sits:

```
q> set[`x;1 4 9 16;`gpu0]
q> y:sqrt x
q> \where y
gpu0
q> set[`z;y+10;`cpu]
q> \where z
cpu
```

Then it gets properly wild: **hardware acceleration**. The docs show explicit GPU placement and .m.cuda, which can compile a supported, typed q lambda into a fused CUDA kernel. .m.hw takes a supported q lambda and targets pipelined Verilog with a latency budget. The project shows FPGA emulation alongside a board-specific path. That distinction matters when you’re looking at a timing figure.

`.m.cuda ` compiles a q lambda into one fused CUDA kernel, checked bit for bit against the CPU on every call, q's nulls and tolerant comparison included:

```
q> g:.m.cuda[{[bid;ask;pos] $[pos<100; 0.5*bid+ask; bid]}; `bid`ask`pos!`f`f`j]
q> g[bid;ask;pos]
```

And `.m.hw` takes the same lambda and compiles it into pipelined Verilog under a latency budget. It either meets the budget or tells you which operation is too slow:

```
q> f:{[bid;ask;pos] $[pos<100; 0.5*bid+ask; bid]}
q> h:.m.hw[f; `bid`ask`pos!`e`e`j; 50]     / 50 ns budget
q> .m.hwinfo h                          / latency, clock, critical path
```

Today, a strategy written in q usually gets rewritten in Verilog or HLS by another team, and the two versions slowly drift apart. Here, the q lambda **is** the specification of the circuit. Your FPGA team may have opinions. There's also an FPGA emulation mode, so you can try all of this on a laptop with no board attached. [CUDA compilation documentation](https://xdb.eco/#cudajit) [q to Verilog](https://xdb.eco/#hw)

## A front end, not just a database

xdb ships live plots, canvases, control panels and a spreadsheet, all driven from q. Here are five-minute VWAP and volume bars from raw trades, as a page with two charts:

```
\l lib/plot.q
n:5000; tr:([] time:2026.01.05D09:30:00+asc n?0D06:30; sym:n?`AAPL`MSFT; price:100+sums -0.5+n?1f; size:1+n?500)
b:0!select vwap:size wavg price, volume:sum size by sym, time:0D00:05 xbar time from tr
.plot.view .plot.page["Five-minute bars from trades";(.plot.line[select time, sym, vwap from b;(enlist `title)!enlist "VWAP"];.plot.bars[select time, sym, volume from b;(enlist `title)!enlist "Volume"])];
```

Paul describes `m` as object-oriented and built with reactive programming in mind, while aiming to preserve existing q behaviour. The public docs show [**functional reactive programming (FRP)**](https://xdb.eco/#frp) as a q library. Its two central ideas are simple enough. A *stream* represents timed events, such as a new quote. A *cell* represents a value that changes over time, such as the latest spread. From there you can express a calculation in terms of its inputs and their updates.

### From the tickerplant to the spreadsheet

That makes the front end more interesting than a chart gallery. Live plots, control panels, canvases and a spreadsheet, all driven from q. The [**browser demo**](https://xdb.eco/demo/) includes live plots and a spreadsheet whose cells can evaluate q in the same session. Imagine a small market-data console where a quote updates the spread, a control changes the threshold, and the view reflects both. You can inspect the data and the calculation while you’re looking at the result. 

And yes, a spreadsheet that speaks q is probably the most realistic route I’ve seen to getting a trader to try a new array language.

## Security built in, post-quantum ready

According to Paul, cryptography sits at the centre of the design rather than at the edge. Connections between processes, chat, packages, licences and files at rest can be encrypted and signed with **post-quantum cryptography**, using the NIST standards **ML-KEM** (key encapsulation) and **ML-DSA** (digital signatures).

Why should a KDB/Q developer care? Because tick history and trading data are exactly the kind of long-lived secrets someone can record today and decrypt later. "Harvest now, decrypt later" is not a theoretical worry for a firm whose data **is** its edge.

## pp: a package manager for q. Finally.

We have all copied `.q` files between repositories and hoped for the best. xdb ships **passepartout** (pp for short, and `.pp` in q), a package manager written in q. It installs from GitHub tags, releases and branches into named environments, resolves semver ranges, and pins exactly what it installed, down to the commit, in a lock file.

```
$ tools/passepartout install hanssmail/quantQ@v2.1
$ tools/passepartout -e research install owner/repo@^1.2
```

```
q> \l lib/passepartout.q
q> .pp.require`quantQ
```

Conflicting versions install side by side. If you've used npm, cargo or uv, you know how much pain that removes.
## A language that checks itself

This is the part I think is pretty exciting. According to xdb.eco, correctness is checked at several levels: CUDA and FPGA kernels against the CPU on every call, regression suites for q semantics, FRP, IPC and the kdb+tick language surface, and sanitizers on the C runtime. At the top sits [**Lean 4 proofs**](https://xdb.eco/#verification) of properties of q and m code. Paul goes a step further: in our conversation he explained that the language can validate itself by **auto-generating** those [**Lean**](https://lean-lang.org/) proofs.

Put that next to post-quantum cryptography and you get an unusual pitch for a trading system. Not only "is it fast?", but "can you prove it does what you think it does?" With AI writing more of our code every month, I think that second question is about to matter a lot more.

## My take and where I would start

**xdb** isn't trying to be the OG Q with a different logo. It asks what a q system would look like if you designed it today: APL back in the family, reactivity in the language, a trading stack in the box, hardware from microcontrollers to FPGAs, post-quantum security and machine-checked proofs. I believe it's one of the most ambitious projects in the Q ecosystem right now.

The public [**browser demo**](https://xdb.eco/demo/) is the easiest way in. Open the APL example, switch to the VWAP plot, then open a spreadsheet and make a cell evaluate q. If that gets you thinking about a tool you’ve always wanted to build, follow the real-time stack example next. Native evaluation is through the project’s invitation-only beta. If you get access, bring a q script you already know well. Look at its results, types and error behaviour, and try the bits your team actually relies on, from IPC to historical reads.

