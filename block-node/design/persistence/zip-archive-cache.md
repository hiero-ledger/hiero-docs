# Historic Zip Archive Cache

## Purpose

The files historic plugin stores blocks in zip archives, 10,000 blocks per archive by default, and serves
reads one block at a time. Without a cache, every single-block read opens the archive's zip filesystem
(reading and indexing the whole central directory) to check that the entry exists, creates a hard link to
the archive, opens the zip filesystem a second time through that link to read the entry, and finally
deletes the link. A subscriber session that streams historic blocks repeats this for every block, so a
10-block chunk that sits in one archive costs about 20 zip filesystem opens and 10 hard link create and
delete pairs, all serialized, where one archive open would do.

The zip archive cache keeps a small number of opened zip filesystems and shares them across block reads,
so consecutive reads from the same archive reuse one open filesystem.

## Goals

* Reads of consecutive blocks from the same archive must reuse one open zip filesystem instead of opening
  the archive for every block.
* A filesystem must never be closed while a reader is using it, except when the plugin stops, and a reader
  must never be handed a closed filesystem.
* The number of open filesystems kept while idle must be bounded by configuration.
* A reader must never be served from a filesystem whose archive was deleted or replaced at the same path,
  once the plugin has finished deleting or replacing it.
* A reader that is already reading an archive must be able to finish, even if retention deletes the archive
  in the meantime.
* The cache must not use locks.
* The cache must not add a dependency.
* The previous per-block accessor must remain available through configuration as a fallback.

### Non-goals

* Caching block contents. The cache keeps archives open; every read still decompresses and parses its
  block.
* Caching reads from the files recent plugin. Recent blocks are individual files and have no central
  directory to reuse.
* Changing the on-disk layout of the historic store.

## Terms

* **Archive**: One zip file of the historic plugin, holding 10^`powersOfTenPerZipFileContents` blocks.
* **Central directory**: The index at the end of a zip file listing every entry. Opening a zip filesystem
  reads it whole and builds an in-memory lookup table from it.
* **Handle**: A cached, open zip filesystem for one archive, with a reference count of the readers currently
  using it.
* **Idle handle**: A handle with a reference count of zero. Only idle handles are closed by eviction.
* **Claimed handle**: A handle whose reference count has been set to `-1` by the thread that is about to close
  it. No reference can be taken from a claimed handle.
* **Retired handle**: A handle removed from the cache because its archive was deleted or replaced. It is
  closed as soon as it becomes idle and is never handed to a new reader.

## Background

### Who reads historic blocks

Historic blocks are read through `HistoricalBlockFacility`, which asks each block provider for a
`BlockAccessor`. The readers of the historic plugin are:

* subscriber sessions that stream a range of blocks to a client, one block after another;
* the block access service, which serves single blocks on request;
* other block nodes backfilling from this one, which fetch chunks of consecutive blocks.

Most of this traffic reads consecutive blocks, and consecutive blocks almost always sit in the same archive.

### The current read path

`ZipBlockArchive.blockAccessor(blockNumber)` does the following for every block:

1. `BlockPath.computeExistingBlockPath` opens the archive with `FileSystems.newFileSystem`, checks that the
   block's entry exists, detects its compression from the entry's magic bytes, and closes the filesystem.
2. `ZipBlockAccessor` creates a hard link to the archive under `<rootPath>/links`, with a random name.
3. Reading the block opens a second zip filesystem through the link, reads the entry, and closes it.
4. Closing the accessor deletes the link.

The hard link exists so that an accessor stays readable when retention deletes the archive between the
moment the accessor is created and the moment it is read: the link keeps the file's data on disk. The links
directory is wiped on startup, so links left behind by a crash do not leak disk space.

Opening a zip filesystem is the expensive step. It reads the whole central directory, which grows with the
number of blocks per archive, and builds a hash table from it. The current path pays this twice per block,
plus two metadata operations for the link, and does the same work again for the next block in the same
archive.

## Entities

### ZipArchiveCache

A map from archive path to handle, bounded by `maxCachedZipArchives`. It offers:

* `acquire(path)`: returns a handle on the file that is at the path now, with a reference already taken for
  the caller, opening the archive on a miss;
* `evict(path)`: called right after an archive is deleted or replaced;
* `close()`: called when the plugin stops.

It is package-private and owned by `ZipBlockArchive`; nothing outside the historic plugin sees it.

### ArchiveHandle

The open `FileSystem` of one archive, the `fileKey()` of the file it was opened on, an atomic reference
count, the time it was last used (for LRU ordering) and a retired flag. Closing a handle
(`AutoCloseable.close()`) releases the caller's reference; it does not close the filesystem by itself.

### CachedZipBlockAccessor

The `BlockAccessor` used when the cache is enabled. It reads its block's entry from the shared handle and
releases its reference exactly once on `close()`, even when `close()` is called concurrently.

### ZipBlockAccessor

The previous accessor, kept as the fallback: each accessor opens its own filesystem through a temporary
hard link.

### AbstractZipBlockAccessor

The code the two accessors share: block number, format conversion, decompression and parsing. Each subclass
only decides how to reach the entry's bytes.

## Design

### Reading a block

1. `ZipBlockArchive.blockAccessor(blockNumber)` computes the archive path and calls `acquire(path)` on the
   cache.
2. `acquire(path)` reads the archive's `BasicFileAttributes`. If the file does not exist, no accessor is
   returned. If it does, its `fileKey()` identifies the file now at the path.
3. If the cache holds a handle for the path, `acquire` takes a reference on it and uses it if the handle's
   `fileKey()` matches. If it does not match, the archive was replaced: `acquire` retires the stale handle,
   which removes it from the cache and closes it once its current readers release it, gives back its
   reference and continues as on a miss. On a miss, it opens the archive read-only with
   `FileSystems.newFileSystem(path, Map.of("accessMode", "readOnly"))` and inserts the new handle. See [Deleted or replaced archives](#deleted-or-replaced-archives).
4. `blockAccessor` looks up the block's entry in the handle's filesystem, using the same entry and compression
   detection as today (`BlockPath.computeExistingBlockPath`, with an overload that takes an open filesystem).
   If the entry is missing, the reference is released and no accessor is returned.
5. If the entry exists, it returns a `CachedZipBlockAccessor` that owns the reference. Reading the block reads
   the entry from the shared filesystem. Closing the accessor releases the reference.

Any exception between steps 3 and 5 releases the reference before it is reported, so a failed lookup never
leaves a handle in use forever.

`FileSystems.newFileSystem(Path, Map)` creates an independent zip filesystem on every call, even for a file
that is already open, so the cache needs no unique paths or hard links. The minimum and maximum stored block
lookups open archives directly and do not go through the cache: they run once, at plugin start.

### Reference counting without locks

Each handle's reference count is an `AtomicInteger` with one sentinel value, `-1`, meaning the handle has
been claimed for closing.

* Taking a reference is a compare-and-set loop that increments the count only while it is zero or more. It
  fails once the handle has been claimed.
* Claiming a handle for closing is a single compare-and-set from `0` to `-1`. It only succeeds while nobody
  holds a reference, and after it succeeds nobody can take one.
* A reader that finds a claimed handle in the map removes it with `remove(path, handle)` and retries,
  opening a fresh handle. The conditional remove matters: a plain `remove(path)` could drop a fresh handle
  that another thread has just inserted, and that handle, neither cached nor retired, would never be closed.
* Releasing a reference is a compare-and-set loop that decrements the count only while it is above zero. On
  a handle that the plugin stop has closed, whose count is `-1`, it does nothing.
* Two threads that miss on the same archive at the same time both open it; `putIfAbsent` keeps one, and the
  other closes its own filesystem and goes back to the lookup. It then finds the cached handle and takes it
  through the hit path, `fileKey()` check included, so it cannot pick up a handle that the winner opened on
  a file that has since been replaced.

So a filesystem is closed only when its count goes from zero to `-1`, which no reader can race. The one
exception is the plugin stop; see [Plugin stop](#plugin-stop). Either way, a handle closes its filesystem
only on the transition into `-1`, so it is closed, and counted as closed, exactly once.

The table below lists the races the protocol has to survive and how each one ends.

| Race                                               | Outcome                                                                                        |
|:---------------------------------------------------|:-----------------------------------------------------------------------------------------------|
| Two readers miss on the same archive               | Both open it; one is cached, the other is closed and its reader goes back to the lookup.       |
| A reader acquires while eviction claims the handle | Exactly one compare-and-set wins. If eviction wins, the reader retries and opens a new handle. |
| A reader acquires while `evict(path)` retires it   | The reader sees the retired flag after taking its reference, releases it and retries.          |
| The last reader releases while `evict(path)` runs  | Both try to claim the idle handle; the compare-and-set lets exactly one of them close it.      |
| One accessor is closed from two threads            | An `AtomicBoolean` in the accessor lets only the first call release the reference.             |
| A reader opens an archive while `evict(path)` runs | The reader re-reads the file's key after inserting and retires its handle if it changed.       |

### Eviction

The cache is bounded by `maxCachedZipArchives`. After each insertion, while the map is larger than the
bound, the least recently used idle handle is claimed, removed with `remove(path, handle)` and closed.
Handles in use are never evicted, so the cache can stay above its bound while they are in use, by at most the
number of archives being read at the same moment, and it shrinks on a later insertion once they are released.
There is no eviction by time.

A reader holds its handle only while it reads one block: a subscriber session closes its accessor after every
block, so between two blocks its handle is idle. When more readers than the bound read different archives at
the same time, each insertion evicts another reader's idle handle, and most reads miss. Each miss still costs
one open of the archive, where the previous accessor costs two opens and a hard link on every read, so a cache
that is too small is slower than one that fits the readers but not slower than the previous accessor.

Finding the least recently used handle scans the map. The map holds a handful of entries, so a scan is
cheaper than keeping a separate ordered structure in step with it.

### Deleted or replaced archives

A zip filesystem keeps reading the file it was opened on. If the archive is deleted, or replaced at the
same path by a new file, a cached handle would keep serving the old content. The plugin therefore calls
`evict(path)` right after it deletes an archive (retention) and right after it links a new archive into
place (moving a completed batch into the historic store). A replace never overwrites the old file in place:
the batch is written to a separate file, the old archive is deleted and the new file is hard-linked to its
path, so the path then names a different file, with a different inode. `evict(path)`:

1. removes the handle from the map, so no new reader can get it;
2. marks it retired;
3. closes it now if it is idle. Otherwise the reader that releases the last reference closes it.

A reader that took a reference just before the handle was retired sees the retired flag after taking the
reference, gives the reference back, and retries with a fresh handle opened on the new file.

`evict(path)` alone does not cover a reader that misses, opens the old file, and inserts its handle after
`evict(path)` has already found nothing to remove: that handle would serve the old file until LRU pushes it
out. Each handle therefore also stores the `fileKey()` of the file it was opened on, read before opening,
and the cache checks it:

* On a hit, the handle is used only if its key equals the key `acquire(path)` has just read. Otherwise the
  reader retires the handle the way `evict(path)` does, gives back its reference and retries.
* On a miss, after inserting its handle, the reader reads the file's attributes once more. If the file is
  gone or its key changed, the reader retires its own handle. Either `evict(path)` ran after the insertion
  and found the handle, or it ran before, and then the change it followed also happened before this check.

The check on a hit costs nothing extra: a read needs one file system call to see whether the archive exists,
and reading the attributes is that call. The second check costs one more call, on misses only. On Linux the
key is the device and inode number. The check relies on two facts. A replace creates a new file, as
described above; an in-place overwrite would keep the inode and the key, and the check would not see it.
And an inode number cannot be reused while a handle is open on the old file. A key is only ever compared
against a handle that is still open, so a replaced archive never has the key of a handle opened on the file
it replaced. Where `fileKey()`
returns `null`, the check is skipped and `evict(path)` alone applies.

A reader that is already reading when retention deletes the archive finishes its read: the open
filesystem holds the file open, and the operating system keeps a deleted file's data until the last open
descriptor on it is closed. This gives the same guarantee the hard link gives today, without creating
links.

A reader that read the file's attributes just before the archive was deleted or replaced can still be
served from the old handle. It gets the content of the old archive, which held the same block numbers and
was valid when the read started, as with any read that starts just before a delete.

### Plugin stop

`stop()` calls `close()` on the cache. `close()` first sets the cache's closed flag, then closes every handle
still in the cache, whether or not it is in use, by setting its count to `-1`. Retired handles that are
still in use are no longer in the cache; the last reader's release closes them. A read that is still
running when the plugin stops fails with a closed-filesystem error, which is reported as an unavailable
block. A reader that releases its reference on a handle closed this way finds the count at `-1` and does
nothing.

`acquire(path)` returns no accessor while the closed flag is set, so a reader that arrives after the stop
opens nothing. A reader that checked the flag just before the stop and then inserts a new handle checks the
flag once more after inserting, and closes its own handle if it is set. Either `close()` set the flag after
the insertion and its sweep finds the handle, or it set it before, and the reader sees it. In both cases the
handle is closed exactly once, because only the transition into `-1` closes it.

### Cost of an open handle

Each cached handle holds:

* one open file descriptor;
* the archive's central directory and the lookup table built from it. With the default of 10,000 blocks
  per archive this is on the order of a megabyte. With `powersOfTenPerZipFileContents` set to its maximum
  of 6 (one million blocks per archive) it grows a hundredfold, so operators who use large archives should
  keep `maxCachedZipArchives` low.

The default bound of 4 keeps both costs small compared with the rest of the node.

### Concurrent reads from one handle

The JDK zip filesystem is safe for concurrent readers. Readers of the same handle share one file channel,
and the JDK serializes the positioned reads on that channel, so concurrent readers of one archive take
turns on each read call. Each read call is short (one entry's bytes, read in buffers), so this costs far
less than opening the archive per block, which is also serialized today. Readers of different archives do
not contend at all.

## Design decisions

### 1. Cache open archives, not block contents

Chosen: keep open zip filesystems and read each block from them on demand.

Rejected alternatives:

* *Cache decoded blocks.* Blocks vary widely in size, so a bound in entries says little about memory, and
  each block is usually read once per reader, so the hit rate would be low. The expensive part is opening
  the archive, not reading one entry.
* *Cache only the result of the entry lookup.* It saves one of the two opens per block but keeps the second
  open and the hard link.
* *Read entries with `java.util.zip.ZipFile` instead of the zip filesystem.* It would also need a cache of
  open `ZipFile`s with the same lifecycle problems, and would duplicate the entry and compression lookup the
  plugin already does through `Path`s.

### 2. Reference counting with compare-and-set, no locks

Chosen: an `AtomicInteger` per handle with a claimed-for-closing sentinel, and a `ConcurrentHashMap` for the
map.

Rejected alternatives:

* *A lock per handle or a global lock.* Every block read would take it, and a global lock would make readers of
  different archives wait on each other. The compare-and-set protocol gives the same guarantees without making
  readers wait.
* *A cache library such as Caffeine.* It is not a dependency today, and its removal listeners close an entry
  when it is evicted, whether or not a reader is still using it. Readers would still need their own
  reference counting on top.
* *Let eviction close a handle in use and make readers retry.* A read that is half done would fail, and
  retrying a read inside an accessor hides errors that the caller should see.

### 3. A soft bound on cached handles

Chosen: the bound counts every handle in the cache, in use or idle, but only idle handles are evicted to
meet it. Handles in use are never evicted, so the map can briefly exceed the bound.

Rejected alternative: a hard bound that makes new readers wait or fail. Waiting needs a lock or a
condition, and failing turns a busy node into one that reports blocks as unavailable.

### 4. No eviction by time

Chosen: an idle handle stays open until it is pushed out by a newer one, deleted by retention, or the
plugin stops.

Rejected alternative: a background task that closes handles idle for longer than a timeout. It adds a
thread and a configuration value to save, with the default bound, four file descriptors and a few
megabytes. It can be added later if the cost of idle handles turns out to matter.

### 5. Explicit invalidation plus a file identity check

Chosen: the plugin calls `evict(path)` after each delete or replace, and every acquire compares the
`fileKey()` stored in the handle with the archive's current one. `evict(path)` closes a deleted archive's
handle right away, so its disk space is freed without waiting for the next read; the identity check closes
the race in which a reader inserts a handle on the old file after `evict(path)` has run.

Rejected alternative: explicit invalidation only. It leaves that race open, and a replaced archive could then
be served from the old file until LRU pushes the handle out.

### 6. Keep the old accessor behind a flag

Chosen: `files.historic.cachedZipAccessorEnabled`, default `false` in the first release. With `false`, reads
go through `ZipBlockAccessor` exactly as today. The default is flipped to `true` in a later release, once the
cache has run on BNCE without problems.

Reason: a shared, long-lived zip filesystem is new to the block node. Shipping it off means an upgrade does
not move every node to it at once, and once it is on, operators can switch back with a configuration change
instead of waiting for a release. The flag and `ZipBlockAccessor` can be removed once the cache has run in
production with the default on for a release or two.

Rejected alternative: default `true` from the first release. Every node that upgrades would switch to the
shared filesystem at the same time, before it has run anywhere under real load.

Rejected alternative: replace `ZipBlockAccessor` outright. It is smaller, but leaves no way back without a
release.

### 7. Leave minimum and maximum block lookups outside the cache

Chosen: the lookups of the lowest and highest stored block keep opening archives directly.

Reason: they run once, when the plugin starts, and look at the archives at the two ends of the store.
Caching them would gain nothing and would fill the cache with archives no reader asked for.

### 8. Open cached archives read-only

Chosen: the cache opens every archive with the zip filesystem's `accessMode` option set to `readOnly`.

Reason: the plugin never writes through a cached filesystem, so today this changes nothing at run time. It
makes a write through a cached filesystem, should one ever be added by mistake, fail at once with
`ReadOnlyFileSystemException`. Without it the zip filesystem would keep the write in memory and write the
whole archive back to its path when the handle closes, and for a retired handle that path may already hold
the archive that replaced it.

Rejected alternative: rely on the zip filesystem's default. It opens a file read-only only when the process
cannot write to it, which says nothing about intent and depends on how the store is mounted.

## Diagram

### Handle lifecycle

```mermaid
stateDiagram-v2
    InUse: In use (in the cache, count > 0)
    Idle: Idle (in the cache, count 0)
    Retired: Retired (out of the cache, count > 0)
    Closed: Closed (count -1)

    [*] --> InUse: acquire misses, opens the archive
    Idle --> InUse: acquire hits, fileKey matches
    InUse --> Idle: last reader releases
    InUse --> Retired: evict(path), or a reader finds a different fileKey
    Idle --> Closed: LRU eviction or evict(path)
    Retired --> Closed: last reader releases
    InUse --> Closed: plugin stop
    Idle --> Closed: plugin stop
    Closed --> [*]
```

Readers can take and release more references while a handle is in use or retired without changing its state.
Every arrow into Closed is the compare-and-set from `0` to `-1`, except plugin stop, which sets `-1`
unconditionally. Plugin stop includes a handle that a reader inserts after the stop has set the closed flag;
the reader closes it the same way. A handle that is already at `-1` is not closed again.

### Reading a block

```mermaid
sequenceDiagram
    participant R as Reader
    participant A as ZipBlockArchive
    participant C as ZipArchiveCache
    participant H as ArchiveHandle
    participant FS as Zip filesystem

    R->>A: blockAccessor(n)
    A->>A: compute archive path
    A->>C: acquire(path)
    C->>C: read the archive's attributes (exists, fileKey)
    alt cache hit
        C->>H: take a reference, check that the handle's fileKey matches
    else cache miss
        C->>FS: FileSystems.newFileSystem(path, accessMode readOnly)
        C->>C: putIfAbsent(path, new handle), if lost close it and go back to the lookup
        C->>C: read the attributes again, retire the handle if the file changed
        C->>C: check the closed flag, close the handle if the cache was closed
        C->>C: evict least recently used idle handles over the bound
    end
    C-->>A: handle (reference held)
    A->>FS: find entry, detect compression
    A-->>R: CachedZipBlockAccessor
    R->>FS: read the block's entry
    R->>A: close accessor
    A->>H: release the reference
```

### Retention deletes an archive that is being read

```mermaid
sequenceDiagram
    participant R as Reader
    participant P as Historic plugin
    participant C as ZipArchiveCache
    participant H as ArchiveHandle

    R->>C: acquire(path)
    C-->>R: handle (count 1)
    P->>P: Files.delete(path)
    P->>C: evict(path)
    C->>C: remove handle from the map
    C->>H: mark retired, try to claim (fails, count is 1)
    R->>H: read the entry (file data is still on disk)
    R->>H: release (count 0, retired)
    H->>H: claim and close the filesystem
```

## Configuration

| Property                                  | Default | Description                                                                                      |
|:------------------------------------------|--------:|:-------------------------------------------------------------------------------------------------|
| `files.historic.cachedZipAccessorEnabled` | `false` | Serve historic reads through the cache. `false` keeps `ZipBlockAccessor`, which opens per block. |
| `files.historic.maxCachedZipArchives`     |     `4` | Maximum archives cached, in use or idle. Set to about the number of concurrent readers plus one. |

The bound counts every cached archive, in use or idle. Archives in use are never evicted, so the cache can
exceed the bound while they are in use (see [Eviction](#eviction)). A reader usually has one archive in use,
and two around an archive boundary, so the bound only needs room for the readers that run at the same time.

The flag is off in the first release and is flipped once the cache has run on BNCE without problems
(decision 6). `ZipBlockAccessor` stays available while the flag exists, so the cached path can be turned off
again without a release if a problem shows up in production.

`maxCachedZipArchives` has a minimum of 1. There is no maximum, because the right value depends on the
number of readers and on the archive size; see [Cost of an open handle](#cost-of-an-open-handle).

The number of concurrent readers is capped by the shared block read bulkhead, `blockReadBulkhead.permits`
(50 by default), which covers every read from block storage. With more readers of different archives than
`maxCachedZipArchives`, the hit rate falls (see [Eviction](#eviction)); the hit and miss counters show
when that happens.

## Metrics

The default is flipped only after the cache has run on BNCE (decision 6), and `maxCachedZipArchives` is
sized to the number of concurrent readers. `files_historic_blocks_read` counts reads on both paths and says
nothing about hits, so the cache adds three metrics of its own:

| Metric                                  | Type    | Description                                                                                   |
|:----------------------------------------|:--------|:----------------------------------------------------------------------------------------------|
| `files_historic_zip_cache_hits`         | Counter | Reads served from a cached handle without opening the archive.                                |
| `files_historic_zip_cache_misses`       | Counter | Reads that opened the archive, once per read however many times it retried.                   |
| `files_historic_zip_cache_open_handles` | Gauge   | Zip filesystems the cache holds open, including retired handles that readers are still using. |

Every `acquire(path)` that returns a handle counts exactly once: as a miss if it opened a filesystem at any
point, including one it closed after losing `putIfAbsent` or retired after the check that follows the
insertion, and as a hit otherwise. An `acquire(path)` that returns nothing (missing archive, failed open,
plugin stopped) counts as neither. Hits plus misses is therefore the number of reads the cache served, and
misses is the number of those reads that paid for an open.

The gauge counts filesystems as they are opened and closed, not the size of the map, so retired handles
are included. A value that stays above `maxCachedZipArchives` while reads are idle points to readers
that do not close their accessors.

The three metrics are registered when the plugin starts, whatever the value of `cachedZipAccessorEnabled`,
like the plugin's other metrics. While the flag is `false` they stay at zero, so dashboards and alerts can
be set up before the flag is turned on.

## Exceptions

* A missing archive file is reported as an unavailable block without opening anything.
* An archive that cannot be opened (corrupt, I/O error) is reported as an unavailable block: the failure is
  logged at WARNING and no accessor is returned. Nothing is inserted into the cache, so every read of that
  archive tries to open it again and logs again.
* A missing entry in an archive that opened is reported as an unavailable block, and the reference taken
  for the lookup is released.
* A failure to close a filesystem, on eviction or at plugin stop, is logged at WARNING and ignored.
* A failure while releasing a reference from `CachedZipBlockAccessor.close()` is logged at WARNING and not
  thrown to the caller.
* A read that runs while the plugin is stopping can fail with a closed-filesystem error. It is reported to
  the reader the same way as any other read failure.

## Performance

`AccessorPerformanceComparisonTest` compares the two accessors on one archive of 2,000 blocks. It is
disabled in the normal test run and is meant to be run by hand. On a developer machine the cached accessor
was between 30 and 60 times faster for sequential chunks and single-threaded random reads. With 16 threads
reading at random from one archive, it was several hundred times faster, because the old accessor
serializes on opening the archive and on creating links. The exact numbers depend on the machine and disk.
The direction does not.

The test archive holds 2,000 blocks, a fifth of a full archive with the default of 10,000. The gap grows
with the number of blocks in the archive. Opening an archive reads its whole central directory, which has
one entry per block, and the previous accessor opens the archive twice on every read. A cache hit looks the
entry up in the table built when the archive was opened, so its cost does not depend on the number of
blocks. On full archives the speedup should therefore grow roughly in proportion to the number of blocks,
somewhat less because decompressing and parsing each block, and the old accessor's link creation,
cost the same whatever the archive size.

## Risks

* **Shared filesystem behaviour under load.** A long-lived zip filesystem shared by many readers is new to
  the block node. The fallback flag (decision 6) covers this.
* **A read that starts just before a delete or replace.** It is served from the old archive, which was
  valid when the read started. See [Deleted or replaced archives](#deleted-or-replaced-archives).
* **Platforms without a file key.** Where `fileKey()` returns `null`, only `evict(path)` protects against
  stale handles, and the race it leaves open applies. The block node runs on Linux, where the key exists.
* **Memory with very large archives.** See [Cost of an open handle](#cost-of-an-open-handle).
* **A reader that never closes its accessor** keeps its handle open forever. This is already true of
  `ZipBlockAccessor`, whose link stays on disk until the next restart. The cache makes the cost one file
  descriptor and one central directory instead of one link.

## Acceptance Tests

* Two reads of blocks in the same archive share one handle, and the archive stays cached after both are
  closed.
* Exceeding the bound closes the least recently used idle archive; an archive in use is never closed by
  eviction.
* Readers of more archives than the bound, taking turns one block at a time and each reading consecutive
  blocks from its own archive, all get the right blocks. Every read misses, the cache holds no more than the
  bound after each read, and every filesystem it opened is closed after the plugin stops. The same readers
  on concurrent threads also all get the right blocks and leave no filesystem open.
* After an archive is deleted or replaced and evicted, a new read sees the new file, and a reader still
  using the old handle can finish its read; the old filesystem closes on the last release.
* A handle opened on an archive that is replaced before the handle is inserted is not served to the next
  reader; one opened on an archive that is deleted before the handle is inserted is closed without waiting
  for LRU eviction.
* A cached handle whose `fileKey()` differs from the archive's current one is retired, and the read is
  served from a fresh handle.
* A reader that loses `putIfAbsent` to a handle opened on the file the archive has since replaced is not
  served from that handle.
* Many threads acquiring the same archive for the first time end up sharing one handle, with balanced
  reference counts.
* Closing one accessor from several threads at once releases its reference exactly once.
* A failed entry lookup releases the reference it took.
* Stopping the plugin closes every cached archive. A reader that releases after the stop leaves the count
  at `-1`, an acquire after the stop returns no accessor and opens nothing, and a handle inserted while the
  stop runs is closed once, with the open handles gauge back at zero.
* A known sequence of reads moves the hit and miss counters by the expected amounts, and a read that loses
  `putIfAbsent` or retires its own handle after inserting counts one miss. The open handles gauge
  counts a retired handle until its last reader releases it, falls to the number of cached handles once all
  readers have closed, and falls to zero after the plugin stops.
* With the default configuration (`cachedZipAccessorEnabled=false`), reads go through `ZipBlockAccessor` as
  before.
