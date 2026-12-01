---
layout: post
title: "Vigil Scores the Phone-Home"
description: "RITA already scores beacons in a Zeek connection log. Vigil now imports that export through the upload path it already had."
keywords: "Vigil, Zeek, beacon, strobe, conn.log, SOC, command and control, threat score"
audio: /audio/posts/Vigil-Scores-the-Phone-Home.mp3
---

[Vigil](https://vigilsoc.org/) already reads alerts. I wrote about that in [No SOC Is an Island](/No-SOC-Is-an-Island/). Before this change, a beacon reached Vigil only after some other system had already described it.

> A **beacon** is a connection that repeats on a regular rhythm. A planted program calls out on a timer, asks for the next order, and goes quiet. The gap between check-ins is the clue.

> A **strobe** is the opposite problem: a pair that connects so often it is basically one continuous shout. It is not keeping a beat, so it does not get a beat score.

> **Zeek** is a network monitor. It watches traffic and writes logs. The connection log, `conn.log`, is one line per connection: who talked to whom, when, how long it lasted, and how many bytes moved.

> A **SOC** (Security Operations Center) is the team, or the software, that watches for attacks and responds to them.

## What Vigil did before

A finding arrived with the rhythm already written down. The text might say a host connected every 60 seconds. The beacon review then graded that one flow. It read the frequency, the port, the name, and the byte counts that were already on the finding, and it sorted the flow into command and control, suspicious, or a benign timer such as a time server or an update check.

> **Command and control** is the channel an attacker uses to send orders to a program they have already planted.

Vigil could judge a beacon story. It did not measure one. Nothing in Vigil read a Zeek `conn.log`, grouped the pairs, or scored how even the gaps were. If the alert never said "every 60 seconds," Vigil had no beacon number to look at.

## How the scoring got into Vigil

My first version built the scoring inside Vigil. The code read the connection log itself. It grouped each source address with each destination address, scored each pair, and printed the pairs with the highest scores first. A pair needed at least 4 connections or it was left off the list. The daemon could run that on a timer and file each pair as a finding.

I opened a pull request for it. The factory closed the request without merging and told me not to reinvent what already exists: RITA already scores beacons. [RITA](https://github.com/activecm/rita) is the analysis tool many SOC teams run next to Zeek. So the work changed shape. Instead of a new Vigil module, the job became getting RITA's beacon export into Vigil through the upload path that already exists, and fixing anything that gets in the way.

The scoring is still worth explaining, because that is what the export carries. Here is how a beacon score is built.

```mermaid
flowchart TD
  log["Zeek conn.log"] --> pairs["Group by source and destination"]
  pairs --> strobe{"86,400+ connections?"}
  strobe -->|yes| fixed["Strobe: fixed 0.8"]
  strobe -->|no| gate{"At least 4 connections?"}
  gate -->|no| skip["Leave it off the list"]
  gate -->|yes| timing["Timing"]
  gate -->|yes| size["Size"]
  gate -->|yes| chart["Hour chart"]
  chart --> shape["Chart score"]
  chart --> span["Duration score"]
  timing --> total["Beacon score, 0 to 1"]
  size --> total
  shape --> total
  span --> total
  total --> level["Beacon threat level"]
  fixed --> level
  dur["Summed connection time"] --> longlevel["Long-connection threat level"]
  level --> base["Pair threat: the higher level wins"]
  longlevel --> base
```

*The log goes in. A ranked list comes out. A pair that keeps a beat gets a beacon score; a pair that shouts gets a fixed score; both then land on a threat level. RITA does this today, and its export is the list Vigil now imports.*

## The four grades behind a beacon score

Four grades go into the average, one quarter each. The weights can change. They have to add up to 1.

The timing grade looks at the gaps between connections. Even gaps score high. A little wobble around one interval still scores high. On the examples the tests repeat, a steady beat scores 1.0, gaps that only wobble from 98 to 102 seconds score 0.995, a short gap alternating with a long one scores 0.746, and a random set of gaps scores 0.083. Those figures are the timing grade alone.

The size grade asks the same question of the byte counts. A check-in often sends about the same amount each time. The size is bytes sent plus bytes received. If Zeek never measured the bytes sent, that row is left out. A dash on the bytes received counts as zero.

The chart cuts the log's time span into 24 hour-long buckets and counts how many connections landed in each hour. A flat chart scores well, because one connection every hour is flat. A second grade looks for one or two common heights, which catches a pair that runs hard and then rests. That second grade stays at 0 unless the pair shows up in at least 11 hours. The higher of the two grades is kept.

The duration grade asks how long the pair kept it up. It scores 0 unless connections fall in at least 6 different hours. A perfect timer that only runs for an hour should not sit next to one that runs all day. Past that line, the grade keeps the higher of two numbers: how much of the log the pair fills, and the longest run of busy hours. Twelve hours in a row is a full streak. A run can wrap from the end of the window back to the start, so a pair that is quiet at noon and busy overnight still counts as one streak.

The shape to remember is the test that scores 1.0 overall. Twenty-four connections, one per hour, the same size every time, from the start of the window to the end. Every grade is 1.0.

## When a pair is a strobe, not a beacon

A pair that connects at least 86,400 times is a strobe. That number is one connection every second for a full day, so it is the point where "keeping a beat" stops being the right description. A strobe skips the four grades entirely and carries a fixed score of 0.8 instead. The threshold and that fixed score are both settings.

This matters because the four grades measure regularity, and a firehose is not regular, it is just loud. Scoring it like a beacon buries the real timers under a pair that never stopped talking.

## From a score to a threat level

A number from 0 to 1 is not yet a threat level. The scoring turns a score into one. It maps a value onto four levels by interpolating between four thresholds and the four level scores they stand for: 0.2, 0.4, 0.6, and 0.8. Below the first threshold the value is not a threat and scores nothing; at the top threshold it caps at 0.8.

Two kinds of value go through that mapping.

A **beacon** score is scaled up to a 0 to 100 range and read against thresholds of 50, 75, 90, and 100. A pair that scores below 0.5 on the four grades is not a threat. A perfect 1.0 beacon lands on the top level.

A **long connection** is judged on time instead of rhythm. The code adds up how long each pair's connections lasted, and reads that total against one hour, four hours, eight hours, and twelve hours. Under an hour scores nothing; twelve hours or more tops out. A connection that simply stays open for most of a day is its own kind of suspicious, whether or not it ever kept a beat.

A pair's overall threat is the higher of its beacon level and its long-connection level. A strobe carries its fixed level. The full engine stacks a few more numbers on top, like prevalence and first-seen, but those need a history store behind them.

## What a high score means

A high score means the rhythm is regular. The far end may be an attacker, a time server, an update check, or a monitoring agent. The old beacon review still does the sorting, and only when a finding already describes the flow. This score does not call that review. It answers the question Vigil could not answer from the log: how much does this pair look like a timer?

The arithmetic is RITA's, the same engine SOC analysts already use, so a high number here means the same kind of regularity a hunter already recognizes. The thresholds and level scores are its shipped defaults.

## What the rescope found

RITA exports its beacon view as a CSV. The header reads `Severity,Source IP,Destination IP,FQDN,Beacon Score,Strobe,Total Duration`, and so on down the row. That file is exactly the ranked list Vigil was going to build itself. So the new job was to feed it through Vigil's existing upload path and see what broke.

Quite a lot broke, and all of it quietly. One of those rows went in through the generic CSV reader and came out as a finding with no severity, no entity context, and the data source stamped `csv_import` no matter what label the upload carried. Three things were in the way.

The addresses were the important one. The reader only looked for entity context in a column holding a JSON blob. A flat export has no such column, so the finding got no addresses at all. The IP-exclusion filter reads `src_ip` and `dst_ip` out of the entity context, and the beacon review skill reads them too. Both were reading nothing. An analyst's exclusion list would silently skip every beacon finding.

Severity kept its capital letter. RITA writes `High`. Vigil gates on the lowercase band names, so `High` matched nothing.

And every re-upload duplicated the file. With no id column in the export, the reader made up a fresh random id for each row each time. Import the same export twice and you get the same beacons twice.

## What the fix does

One commit, four files, no migration and no new table.

The generic CSV reader now normalizes the header (trim it, lowercase it, turn spaces into underscores) and reads the columns through the same alias table the Parquet importer already uses. `Source IP` becomes `source_ip`, which lands as `src_ip`. Severity goes in lowercase. A row with a `Beacon Score` and no `anomaly_score` uses the beacon score. A row that names a source and a destination gets a title, `10.55.182.100 → 13.107.3.128`, because a scored pair with a blank title is useless in a triage queue. The finding id comes from the row's own content, so importing the same file twice is one import and one skip. And the label typed at upload time finally reaches the finding.

The upload path is what the factory named, so that is what got fixed. The two smaller entry points that also read CSVs still don't carry a source label, and RITA's prevalence and first-seen columns ride along un-parsed, because those need RITA's history store rather than the log.

## Where the work sits

The branch is `feat/rita-csv-import` and the pull request is open now: [PR #5566](https://github.com/Vigil-SOC/vigil/pull/5566). The earlier one, [PR #5520](https://github.com/Vigil-SOC/vigil/pull/5520), is closed; its scoring engine is the idea that got folded into RITA's.

I ran the whole thing on the test box rather than trust the unit tests. RITA v5.1.2 scored a slice of a real enterprise capture, and I uploaded its 7-row beacon export through the live console with the source set to `rita`. Seven rows became seven findings, each with both addresses in its entity context, its severity lowercased, its beacon score in the anomaly field, and its pair title drawn. Uploading the same file again reported 7 duplicates skipped and imported nothing. That is the behavior an analyst would expect and the behavior the old reader did not give.

[Vigil](https://github.com/Vigil-SOC/vigil) is Apache 2.0. Zeek's connection log is documented in the [Zeek manual](https://docs.zeek.org/en/master/logs/conn.html).

*I wrote the first version of this. The factory talked me out of it, and the second version is smaller. It is not in a Vigil release yet. Nobody paid me for this post.*
