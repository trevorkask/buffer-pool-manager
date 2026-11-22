# Buffer Pool Manager

A buffer pool manager for the CMU 15-445 BusTub project. It keeps database pages in memory, loads them from disk when needed, and writes modified pages back before reusing their frames.

Some key features that I implemented:

- Adaptive Replacement Cache (ARC) to balance recently and frequently used pages
- A background disk scheduler for queued reads and writes
- Read and write page guards that manage locks and release pinned pages automatically
- Page allocation, fetching, deletion, and pin-count tracking
- Dirty-page flushing and eviction when the buffer pool fills up
- Synchronization for concurrent page access and flushing

The tests cover page replacement, disk request ordering, page-guard moves, pinned pages, and flushing while another thread holds a write guard.
