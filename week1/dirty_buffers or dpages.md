```
In PostgreSQL, a dirty buffer (or dirty page) is an 8 KB block of data that has been modified in memory (shared_buffers) by a query, but has not yet been written back to the physical data files on disk.
When a page is loaded from disk into memory and remains unchanged, it is called a clean buffer. Once an INSERT, UPDATE, DELETE, or even a SELECT (updating hint bits) modifies that data in RAM, PostgreSQL flags it as "dirty".
```

## Why PostgreSQL Uses Dirty Buffers

Writing directly to disk every time a row changes would make the database extremely slow. Instead, PostgreSQL uses a deferred-write strategy:
• Fast Transactions. Changes are made rapidly in RAM.
• Batching I/O. If a page is updated multiple times in a few seconds, PostgreSQL modifies it in memory repeatedly and only writes the final version to disk once later on.
• Crash Safety via WAL. Even though dirty pages sit in memory unsaved to the main data files, your data is still safe. PostgreSQL writes every change sequentially to the Write-Ahead Log (WAL) on disk before marking the page dirty in memory. If the server crashes, PostgreSQL replays the WAL to recover those dirty changes.

## How Dirty Buffers Get Written to Disk

Before a dirty buffer can be evicted from memory to make room for new data, it must be flushed to disk. PostgreSQL handles this through three mechanisms:
1. Checkpointer. A periodic background process that flushes all dirty buffers to disk at once to establish a consistent recovery point.
2. Background Writer (bgwriter). A continuous process that slowly trickles dirty buffers out to disk in the background so that memory always has clean slots ready.
3. Backend Processes (Query Workers). If a user query needs a free memory slot and none are clean, the query process itself is forced to stop, write a dirty buffer to disk, and wait for the I/O to finish before continuing. (Note: Seeing high written counts in EXPLAIN (ANALYZE, BUFFERS) indicates this is happening.)

## How to Inspect Them

You can view how many dirty buffers are currently sitting in your memory using the official pg_buffercache extension:
``` sql
CREATE EXTENSION IF NOT EXISTS pg_buffercache;

SELECT isdirty, count(*) 
FROM pg_buffercache 
GROUP BY isdirty;


