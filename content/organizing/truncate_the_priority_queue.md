---
title: "Truncate your priority queue"
date: 2026-12-21T00:00:00+00:00
draft: false
categories:
  - Notes
  - Organizing
  - Tactics
tags:
  - task-management
  - prioritization
description: A priority queue that gets log(N) sorted is nice. A priority queue you can actually re-sort is better.
series: "Organizing Systems"
slug: truncate-the-priority-queue
distribution:
  linkedin:
    status: pending
    payload_snippet: A priority queue you can actually re-sort beats one that gets log(N) sorted.
    link_posted: ""
  reddit:
    status: pending
    target_subreddits:
      - productivity
    link_posted: ""
  grimm_network:
    status: pending
    thread_id: ""
---

Having a priority queue that gets log(N) sorted is nice. Like math.

The problem is that priorities change - so the queue requires re-sorting. And re-sorting a long queue constantly gets confusing as to where to focus. The queue becomes a monument to every obligation you have ever had, and looking at it becomes its own procrastination.

## Head and tail

The fix is deliberately unmathematical: break the queue in two categories.

- **Head: projects.** Well specified, with a next action, actively moving.
- **Tail: sometimes/maybe.** Maybe specified - maybe just project ideas that need more research.

This makes the working queue a manageable size - three to five items. Easy to sort, easy to re-sort when dynamic priorities change. Once the head is exhausted, new items get promoted from the tail. The tail is not deleted - it is *parked*, which is different from forgotten.

Batching helps here too: grouping similar tasks means the effective queue is sometimes much bigger than a few - but the number of context switches plummets, because grouped items ride the same trip.

## The Eisenhower footnote

The classic urgent/important matrix still earns its place as a quick sort within the head:

- urgent + important: do it - and get help if needed
- urgent + not important: delegate
- important + not urgent: do it, and block schedule for the deep work
- not urgent + not important: delete (skip)

There is even a variation worth trying: sorting priorities by long/short-term impact. Urgency and importance are just impact laid out over different timescales - the higher the sum, the higher the priority.

## When overwhelmed

Two safety valves:

1. **Max-tasks minus 2** (Bustamante). There is a limit to how many threads you can keep in flight simultaneously. Respect it - leave two slots of slack, because every async thread you start *will* eventually break something.
2. **The ad-hoc todo list.** Whenever confused or swamped, make a fresh list of things that need done - and start doing them. This shows most benefit when dizzy, with many competing concerns. Walk them one by one. Then throw away the list - it was a tool, not a record.

## The deeper point

A truncated queue is a commitment device. Every item you refuse to promote from tail to head is a small "no" - and the ability to say no, with a reason, is the actual productivity skill. The queue is just where the no's live.