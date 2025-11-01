# Chapter 3: Storage and Retrieval - Summary
## Designing Data-Intensive Applications by Martin Kleppmann

---

## SECTION 1: COMPREHENSIVE STUDY SUMMARY
*For thorough understanding and study purposes*

### Overview
Chapter 3 explores how databases store data on disk and retrieve it efficiently. It covers fundamental storage engine concepts, indexing strategies, and the trade-offs between different approaches.

### Main Topics Covered

#### 1. Data Structures That Power Your Database

**1.1 The Simplest Database**
- Basic append-only file approach
- Simple write operation: append to file
- Simple read operation: scan entire file (O(n))
- Problems: poor read performance for large datasets

**1.2 Hash Indexes**
- In-memory hash map pointing to byte offsets
- Keys mapped to byte offsets in data file
- Fast O(1) lookups for exact key matches
- Limitations:
  - Hash map must fit in memory
  - Range queries inefficient
  - Hash collisions need handling
- Implementation considerations:
  - File format (binary vs text)
  - Deleting records (tombstones)
  - Crash recovery (rebuild hash map)
  - Partially written records
  - Compression

**1.3 SSTables and LSM-Trees**

**SSTable (Sorted String Table) Visual Diagram:**

```
┌─────────────────────────────────────────────────────────────┐
│                   SSTable Structure                         │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  File: sstable-001.db                                      │
│  ┌──────────────┬──────────────┬──────────────┐           │
│  │ Key: apple   │ Key: banana  │ Key: cherry  │           │
│  │ Value: red   │ Value: yellow│ Value: red   │           │
│  └──────────────┴──────────────┴──────────────┘           │
│         │              │              │                   │
│    Byte: 0        Byte: 50       Byte: 100               │
│                                                             │
│  ✓ Keys are SORTED lexicographically                       │
│  ✓ Sequential write to disk (fast!)                        │
│  ✓ Each key appears only once in this segment              │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│              Memtable → SSTable Write Process               │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  STEP 1: In-Memory Memtable (Balanced Tree)                │
│  ┌────────────────────────────────────┐                    │
│  │   MEMTABLE (In-Memory)             │                    │
│  │                                    │                    │
│  │     cherry: red                    │                    │
│  │        ↑                           │                    │
│  │    banana: yellow                  │                    │
│  │        ↑                           │                    │
│  │     apple: red                     │                    │
│  │                                    │                    │
│  │  [Sorted by key for fast lookup]   │                    │
│  └────────────────────────────────────┘                    │
│                  │                                          │
│                  │ When memtable fills up                   │
│                  ▼                                          │
│  STEP 2: Flush to Disk as SSTable                          │
│  ┌────────────────────────────────────┐                    │
│  │   SSTable-001.db (On Disk)         │                    │
│  │                                    │                    │
│  │  apple:red│banana:yellow│cherry:red│                    │
│  │                                    │                    │
│  │  [Sequential write = Fast!]        │                    │
│  └────────────────────────────────────┘                    │
│                                                             │
│  STEP 3: Clear memtable, start fresh                       │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│              LSM-Tree Compaction Process                    │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  BEFORE COMPACTION:                                        │
│  ┌──────────────────────────────────────────┐             │
│  │ Level 0 (Newest)                         │             │
│  │ ┌────────┐ ┌────────┐ ┌────────┐         │             │
│  │ │SST-001 │ │SST-002 │ │SST-003 │         │             │
│  │ │apple:r │ │banana:y│ │cherry:r│         │             │
│  │ │banana:y│ │grape:g │ │date:br │         │             │
│  │ └────────┘ └────────┘ └────────┘         │             │
│  └──────────────────────────────────────────┘             │
│                    │                                        │
│                    ▼ Compaction merges overlapping keys    │
│  ┌──────────────────────────────────────────┐             │
│  │ Level 1 (Older)                          │             │
│  │ ┌────────────────────┐                   │             │
│  │ │   SST-100 (merged) │                   │             │
│  │ │ apple:r            │                   │             │
│  │ │ banana:y           │                   │             │
│  │ │ cherry:r           │                   │             │
│  │ │ date:br            │                   │             │
│  │ │ grape:g            │                   │             │
│  │ └────────────────────┘                   │             │
│  └──────────────────────────────────────────┘             │
│                                                             │
│  Key Points:                                               │
│  • Newer values overwrite older ones                        │
│  • Merge sort algorithm (O(n) efficiency)                  │
│  • Removes duplicates and deleted keys                      │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                  Read Operation Process                     │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Query: Get value for key "banana"                         │
│                                                             │
│  STEP 1: Check Memtable (Most Recent)                      │
│  ┌─────────────┐                                           │
│  │  MEMTABLE   │ → Not found? Continue...                  │
│  │  (in-memory)│                                           │
│  └─────────────┘                                           │
│         │                                                   │
│  STEP 2: Check SSTables (Newest First)                    │
│         │                                                   │
│         ▼                                                   │
│  ┌─────────────┐                                           │
│  │  SST-003    │ → Check (use binary search)              │
│  └─────────────┘                                           │
│         │                                                   │
│         ▼ (if not found)                                    │
│  ┌─────────────┐                                           │
│  │  SST-002    │ → Check                                  │
│  └─────────────┘                                           │
│         │                                                   │
│         ▼ (if not found)                                    │
│  ┌─────────────┐                                           │
│  │  SST-001    │ → Found! Return "yellow"                │
│  └─────────────┘                                           │
│                                                             │
│  Optimization: Bloom Filters                                │
│  • Fast check: "key definitely not here"                    │
│  • Skips unnecessary SSTable reads                          │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│              Complete LSM-Tree Architecture                 │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│                    WRITE PATH                               │
│                         │                                   │
│                    ┌────▼────┐                             │
│                    │  WAL    │ (Write-Ahead Log)           │
│                    │ (disk)  │ (for crash recovery)         │
│                    └────┬────┘                             │
│                         │                                   │
│                    ┌────▼────┐                             │
│                    │Memtable │ (in-memory, sorted tree)     │
│                    │         │                             │
│                    └────┬────┘                             │
│                         │ (when full)                       │
│                    ┌────▼────┐                             │
│                    │SSTable  │ (immutable, on disk)         │
│                    │Level 0  │                             │
│                    └────┬────┘                             │
│                         │ (compaction)                      │
│                    ┌────▼────┐                             │
│                    │SSTable  │                              │
│                    │Level 1  │                             │
│                    └─────────┘                             │
│                                                             │
│                    READ PATH                               │
│                    ┌─────────┐                            │
│                    │ Query    │                            │
│                    └────┬─────┘                            │
│                         │                                   │
│            ┌────────────┼────────────┐                     │
│            │            │            │                      │
│      ┌─────▼───┐  ┌────▼────┐  ┌───▼────┐                │
│      │Memtable │→ │SST L0   │→ │SST L1  │                │
│      │(check)  │  │(newest) │  │(older)  │                │
│      └─────────┘  └─────────┘  └─────────┘                │
│                                                             │
│      Return first value found (newest wins)                 │
└─────────────────────────────────────────────────────────────┘
```

**Key Concepts:**
- **SSTable (Sorted String Table)**:
  - Sequence of key-value pairs sorted by key
  - Each key appears only once per segment
  - Merging segments is efficient (merge sort)
  
- **Constructing SSTables**:
  - In-memory balanced tree (memtable) for writes
  - When memtable reaches threshold, write as SSTable
  - Reads check memtable first, then SSTables in reverse order
  
- **LSM-Tree (Log-Structured Merge-Tree)**:
  - Algorithm for maintaining SSTables
  - Background compaction merges segments
  - Tiers/levels: newer segments in higher tiers
  - Write-optimized data structure
  
- **Performance characteristics**:
  - Write throughput: very high (sequential writes)
  - Read performance: good with Bloom filters
  - Compaction strategies: size-tiered, leveled compaction
  
- **Downsides**:
  - Compaction can impact ongoing operations
  - High write amplification

**1.4 B-Trees**

**B-Tree and B+ Tree Visual Diagrams:**

```
┌─────────────────────────────────────────────────────────────┐
│                    Basic B-Tree Structure                   │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Typical B-Tree (Data in Internal Nodes)                    │
│                                                             │
│                         ┌─────────┐                         │
│                         │  ROOT   │                         │
│                         │  [P, S] │ ← Keys with data        │
│                         │         │                         │
│                         └───┬─┬───┘                         │
│                             │ │                             │
│              ┌──────────────┘ └──────────────┐              │
│              │                               │              │
│         ┌────▼────┐                    ┌────▼────┐          │
│         │ BRANCH  │                    │ BRANCH  │          │
│         │ [C, F]  │                    │ [T, X]  │          │
│         └───┬─┬───┘                    └───┬─┬───┘          │
│             │ │                            │ │              │
│      ┌──────┘ └──────┐              ┌──────┘ └──────┐       │
│      │               │              │               │       │
│  ┌───▼───┐       ┌───▼───┐      ┌───▼───┐       ┌───▼───┐   │
│  │ LEAF  │       │ LEAF  │      │ LEAF  │       │ LEAF  │   │
│  │[A,B]  │       │[D,E]  │      │[Q,R]  │       │[Y,Z]  │   │
│  └───────┘       └───────┘      └───────┘       └───────┘   │
│                                                             │
│  Key Properties:                                            │
│  • Each page has min/max number of keys (e.g., 2-4 keys)    │
│  • Balanced tree: all leaves at same depth                  │
│  • Data stored in internal nodes AND leaves                 │
│  • Page size typically 4KB (optimized for disk I/O)         │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                    B+ Tree Structure                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  B+ Tree (ALL Data in Leaf Nodes Only)                      │
│                                                             │
│                         ┌─────────┐                         │
│                         │  ROOT   │                         │
│                         │[P, S]   │ ← Keys only (pointers)  │
│                         └───┬─┬───┘                         │
│                             │ │                             │
│              ┌──────────────┘ └──────────────┐              │
│              │                               │              │
│         ┌────▼────┐                    ┌────▼────┐         │
│         │ BRANCH  │                    │ BRANCH  │         │
│         │[C, F]   │                    │[T, X]   │         │
│         │(keys)   │                    │(keys)   │         │
│         └───┬─┬───┘                    └───┬─┬───┘         │
│             │ │                            │ │             │
│      ┌──────┘ └──────┐              ┌──────┘ └──────┐      │
│      │               │              │               │      │
│  ┌───▼───┐       ┌───▼───┐      ┌───▼───┐       ┌───▼───┐  │
│  │ LEAF  │       │ LEAF  │      │ LEAF  │       │ LEAF  │  │
│  │[A,B]  │       │[D,E]  │      │[Q,R]  │       │[Y,Z]  │  │
│  │DATA   │       │DATA   │      │DATA   │       │DATA   │  │
│  │  ↓    │←──────│  ↓    │←─────│  ↓    │←──────│  ↓    │  │
│  └───────┘       └───────┘      └───────┘       └───────┘  │
│      │                                              │      │
│      └──────→ Leaf nodes linked (range scans) ←─────┘ 
│                                                             │
│  Key Differences from B-Tree:                               │
│  ✓ ALL data stored ONLY in leaf nodes                       │
│  ✓ Internal nodes only store keys (as separators)           │
│  ✓ Leaf nodes linked together (enables range scans)         │
│  ✓ More efficient for range queries                         │
│  ✓ Better cache utilization                                 │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│              B-Tree vs B+ Tree Comparison                   │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  B-Tree Structure:                                          │
│  ┌─────────┐                                                │
│  │ ROOT    │ ← Can store data here                          │
│  │ Key: 50 │                                               │
│  │ Data:...│                                               │
│  └───┬─┬───┘                                               │
│      │ │                                                   │
│  ┌───▼───┐  ┌───▼───┐                                      │
│  │ LEAF  │  │ LEAF  │ ← Also stores data                   │
│  │[30,40]│  │[60,70]│                                     │
│  │Data...│  │Data...│                                     │
│  └───────┘  └───────┘                                     │
│                                                             │
│  B+ Tree Structure:                                         │
│  ┌─────────┐                                               │
│  │ ROOT    │ ← Only keys, NO data                          │
│  │ Key: 50 │                                               │
│  └───┬─┬───┘                                               │
│      │ │                                                   │
│  ┌───▼───┐  ┌───▼───┐                                      │
│  │ LEAF  │→ │ LEAF  │ ← ALL data here, linked together    │
│  │[30,40]│  │[60,70]│                                     │
│  │Data...│  │Data...│                                     │
│  └───────┘  └───────┘                                     │
│                                                             │
│  When to use B-Tree vs B+ Tree:                             │
│  • B-Tree: When exact match queries are common              │
│  • B+ Tree: When range queries are important (most DBs)     │
│  • B+ Tree: Better for sequential access                    │
│  • B+ Tree: More efficient disk usage                       │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                  B-Tree Insert Operation                    │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Example: Insert key 45                                     │
│                                                             │
│  STEP 1: Find the correct leaf page                        │
│  ┌─────┐                                                   │
│  │ROOT │                                                   │
│  │ [50]│                                                   │
│  └──┬──┘                                                   │
│     │                                                       │
│  ┌──▼──┐    ┌──▼──┐                                       │
│  │[30] │    │[60] │                                       │
│  └─────┘    └─────┘                                       │
│     │                                                       │
│     ▼ Search path: Root → Left (45 < 50)                  │
│                                                             │
│  STEP 2: Insert into leaf page                             │
│  ┌─────────────┐                                           │
│  │ LEAF PAGE   │                                           │
│  │ [30, 40]    │ → Insert 45 → [30, 40, 45]              │
│  └─────────────┘                                           │
│                                                             │
│  STEP 3: If page is full, split it                         │
│  BEFORE:                                                    │
│  ┌─────────────────┐                                       │
│  │ [30, 40, 45, 50]│ ← Full! (assume max 4 keys)         │
│  └─────────────────┘                                       │
│                                                             │
│  AFTER SPLIT:                                               │
│  ┌─────────┐      ┌─────────┐                             │
│  │[30, 40] │      │[45, 50] │ ← Two pages created        │
│  └─────────┘      └─────────┘                             │
│       │              │                                     │
│       └──────┬───────┘                                     │
│              ▼                                             │
│         Update parent with separator key (45)              │
│                                                             │
│  STEP 4: If root splits, tree height increases             │
│  ┌─────┐                                                   │
│  │ROOT │ → Splits into two, new root created              │
│  │ [50]│                                                   │
│  └─────┘                                                   │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                  B-Tree Delete Operation                    │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Example: Delete key 40                                    │
│                                                             │
│  STEP 1: Find the key                                       │
│  ┌─────┐                                                   │
│  │ROOT │                                                   │
│  │ [50]│                                                   │
│  └──┬──┘                                                   │
│     │                                                       │
│  ┌──▼──┐                                                    │
│  │[30, │                                                    │
│  │ 40, │ ← Found!                                          │
│  │ 45] │                                                    │
│  └─────┘                                                    │
│                                                             │
│  STEP 2: Delete from leaf                                   │
│  BEFORE: [30, 40, 45]                                       │
│  AFTER:  [30, 45]                                           │
│                                                             │
│  STEP 3: Check if merge needed                              │
│  ┌─────────────────────────────────────────┐              │
│  │ Minimum keys per page: 2                 │              │
│  │ Current keys: [30, 45] (2 keys) ✓       │              │
│  │ Action: No merge needed                  │              │
│  └─────────────────────────────────────────┘              │
│                                                             │
│  If page had only 1 key (below minimum):                    │
│  ┌─────────┐     ┌─────────┐                              │
│  │[30]     │     │[50,60]  │                              │
│  └─────────┘     └─────────┘                              │
│       │              │                                      │
│       └──────┬───────┘                                      │
│              ▼ Merge                                        │
│  ┌─────────────┐                                            │
│  │[30, 50, 60] │ ← Merged page                             │
│  └─────────────┘                                            │
│                                                             │
│  STEP 4: Update parent if needed                            │
│  ┌─────┐                                                    │
│  │ROOT │ ← May need to update separator                    │
│  │ [45]│                                                    │
│  └─────┘                                                    │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                  B-Tree Read Operation                      │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Query: Find key 45                                         │
│                                                             │
│  STEP 1: Start at root                                      │
│  ┌─────────┐                                               │
│  │  ROOT   │                                               │
│  │ [30, 60]│ ← Compare: 45 is between 30 and 60           │
│  └───┬─┬───┘                                               │
│      │ │                                                   │
│      │ │ 45 > 30, so go right                              │
│      │ │                                                   │
│  ┌───▼───┐                                                 │
│  │BRANCH │                                                 │
│  │[40,50]│ ← Compare: 45 is between 40 and 50            │
│  └───┬─┬─┘                                                 │
│      │ │                                                   │
│      │ │ 45 > 40, go right                                │
│      │ │                                                   │
│  ┌───▼───┐                                                 │
│  │ LEAF  │                                                 │
│  │[45,46]│ ← Found! Return data                           │
│  └───────┘                                                 │
│                                                             │
│  Time Complexity: O(log n)                                  │
│  • Height of tree: log(n) base (branching factor)          │
│  • Branching factor: typically 100-1000 (keys per page)    │
│  • Very shallow trees even for billions of records          │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│            B+ Tree Range Query (Range Scan)                 │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Query: Find all keys between 40 and 70                     │
│                                                             │
│  STEP 1: Find starting point (40)                           │
│  ┌─────┐                                                   │
│  │ROOT │                                                   │
│  │ [50]│                                                   │
│  └──┬──┘                                                   │
│     │                                                       │
│  ┌──▼──┐                                                    │
│  │[30, │                                                    │
│  │ 40, │ ← Found leaf with 40                               │
│  │ 45] │                                                    │
│  └──┬──┘                                                    │
│     │                                                       │
│  STEP 2: Follow linked list in leaf nodes                   │
│     │                                                       │
│     ▼                                                       │
│  ┌──────┐ → ┌──────┐ → ┌──────┐ → ┌──────┐              │
│  │[30,  │   │[50,  │   │[60,  │   │[80,  │              │
│  │ 40,  │   │ 55]  │   │ 65,  │   │ 90]  │              │
│  │ 45]  │   │      │   │ 70]  │   │      │              │
│  └──────┘   └──────┘   └──────┘   └──────┘              │
│     │         │           │                               │
│     └─────────┴───────────┘ ← Scan until 70                 │
│                                                             │
│  Return: [40, 45, 50, 55, 60, 65, 70]                       │
│                                                             │
│  Advantages of B+ Tree for range queries:                  │
│  • Leaf nodes are linked (no need to traverse up/down)     │
│  • Sequential disk reads (faster than random I/O)          │
│  • Very efficient for "SELECT * WHERE key BETWEEN..."       │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│         B-Tree Page Structure (4KB Page Example)            │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Typical Page Layout:                                       │
│  ┌──────────────────────────────────────────┐              │
│  │ PAGE HEADER (metadata)                   │              │
│  │ • Page type (internal/leaf)              │              │
│  │ • Number of keys                         │              │
│  │ • Pointer to parent                      │              │
│  ├──────────────────────────────────────────┤              │
│  │ KEYS SECTION                             │              │
│  │ ┌─────┬─────┬─────┬─────┐                │              │
│  │ │Key1 │Key2 │Key3 │Key4 │                │              │
│  │ └─────┴─────┴─────┴─────┘                │              │
│  ├──────────────────────────────────────────┤              │
│  │ DATA SECTION (or pointers for internal)  │              │
│  │ ┌─────┬─────┬─────┬─────┐                │              │
│  │ │Data1│Data2│Data3│Data4│                │              │
│  │ └─────┴─────┴─────┴─────┘                │              │
│  ├──────────────────────────────────────────┤              │
│  │ POINTERS SECTION                         │              │
│  │ ┌─────┬─────┬─────┬─────┬─────┐          │              │
│  │ │Ptr1 │Ptr2 │Ptr3 │Ptr4 │Ptr5 │          │              │
│  │ └─────┴─────┴─────┴─────┴─────┘          │              │
│  └──────────────────────────────────────────┘              │
│                                                            │
│  Page Size: 4KB (4096 bytes) - optimized for disk I/O      │
│  Branching Factor: ~500 keys per page (varies)             │
│  Tree Height: 3 levels = 500³ = 125 billion records        │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│        B-Tree Write-Ahead Log (WAL) for Durability         │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Write Operation Flow:                                      │
│                                                             │
│  1. Client Request: Update key 50                          │
│     │                                                       │
│  2. Write to WAL (Append-only log)                          │
│     │                                                       │
│     ▼                                                       │
│  ┌──────────────────┐                                      │
│  │  WAL FILE        │                                      │
│  │  [log entry 1]   │                                      │
│  │  [log entry 2]   │                                      │
│  │  [log entry 3]   │ ← Write here FIRST!                 │
│  │  Update: key=50  │                                      │
│  └──────────────────┘                                      │
│     │                                                       │
│  3. Update B-Tree page in memory                           │
│     │                                                       │
│     ▼                                                       │
│  ┌─────────────┐                                           │
│  │ B-Tree Page │                                           │
│  │ (in memory) │                                           │
│  │ Update key  │                                           │
│  └─────────────┘                                           │
│     │                                                       │
│  4. Flush to disk (asynchronously)                         │
│     │                                                       │
│     ▼                                                       │
│  ┌─────────────┐                                           │
│  │ Disk File   │                                           │
│  │ (B-Tree)    │                                           │
│  └─────────────┘                                           │
│                                                             │
│  Why WAL?                                                   │
│  • If crash happens, replay WAL to recover                │
│  • Ensures durability (ACID properties)                    │
│  • Fast: sequential append is faster than random write     │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│         Database Usage: B-Tree vs B+ Tree                   │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  B-Tree Usage:                                              │
│  ┌─────────────────────────────────┐                       │
│  │ • MongoDB (default)             │                       │
│  │ • Some NoSQL databases          │                       │
│  │ • Good for: Point queries       │                       │
│  └─────────────────────────────────┘                       │
│                                                             │
│  B+ Tree Usage (Most Common):                              │
│  ┌─────────────────────────────────┐                       │
│  │ • MySQL (InnoDB)                │                       │
│  │ • PostgreSQL                    │                       │
│  │ • Oracle Database                │                       │
│  │ • SQL Server                     │                       │
│  │ • SQLite                         │                       │
│  │ • Most relational databases     │                       │
│  │                                 │                       │
│  │ Why B+ Tree?                    │                       │
│  │ • Range queries are common      │                       │
│  │ • Sequential access optimized   │                       │
│  │ • Better space utilization      │                       │
│  └─────────────────────────────────┘                       │
│                                                             │
│  Note on "B- Tree":                                        │
│  • "B- Tree" is just another name for standard B-Tree       │
│  • Not a separate variant                                  │
│  • The main variants are: B-Tree and B+ Tree              │
└─────────────────────────────────────────────────────────────┘
```

**Key Concepts:**
- **B-Tree Structure**:
  - Fixed-size blocks/pages (typically 4KB)
  - Root, branch, and leaf pages
  - Branch pages contain ranges and references
  - Leaf pages contain actual data
  
- **B+ Tree (Optimized B-Tree)**:
  - ALL data stored ONLY in leaf nodes
  - Internal nodes only contain keys (separators)
  - Leaf nodes linked together (enables efficient range scans)
  - Most databases use B+ Tree variant
  
- **Operations**:
  - **Lookup**: O(log n) - logarithmic depth
  - **Insert**: Find page, insert, split if full
  - **Delete**: Find, mark for deletion, merge if needed
  - **Range Scan**: Follow leaf node links (B+ Tree)
  
- **Making B-trees reliable**:
  - Write-ahead log (WAL) for crash recovery
  - Latch-free concurrency (copy-on-write)
  
- **Database Usage**:
  - B-Tree: MongoDB (default), some NoSQL databases
  - B+ Tree: MySQL, PostgreSQL, Oracle, SQL Server (most RDBMS)
  
- **Comparison with LSM-Trees**:
  - B-trees: faster reads, slower writes
  - LSM-trees: faster writes, slower reads
  - LSM-trees: better compression
  - B-trees: more predictable performance

**1.5 Other Indexing Structures**
- **Secondary indexes**:
  - Index on non-key columns
  - Key-value indexes: key -> list of row IDs
  - Non-unique indexes create value -> row ID mapping
  
- **Storing values within index**:
  - Clustered index: stores row data in index
  - Non-clustered index: stores row ID reference
  - Covering index: includes some columns in index
  - Trade-off: faster queries vs slower writes
  
- **Multi-column indexes**:
  - Concatenated index (index on (A, B))
  - Order matters: can efficiently query (A) or (A, B)
  - Less efficient for querying just (B)
  - Reverse index for bidirectional queries
  
- **Full-text search and fuzzy indexes**:
  - Lucene uses term dictionary similar to SSTable
  - Supports typos and fuzzy queries
  
- **Everything in memory**:
  - RAMCloud: in-memory key-value store
  - VoltDB: in-memory database
  - Anti-caching: evict least recently used to disk

#### 2. Transaction Processing or Analytics?

**2.1 Data Warehousing**
- OLTP (Online Transaction Processing):
  - Many users making small queries
  - Low latency, high availability
  - Small amount of data accessed per query
  
- OLAP (Online Analytical Processing):
  - Small number of complex queries
  - Aggregations over large datasets
  - Data warehouses: separate DB for analytics
  - ETL (Extract, Transform, Load) process

**2.2 Stars and Snowflakes: Schemas for Analytics**
- **Star schema (dimensional modeling)**:
  - Fact table: events at particular time
  - Dimension tables: properties of events
  - Example: fact table (sales), dimensions (product, customer, date)
  
- **Snowflake schema**:
  - Dimension tables further normalized
  - More complex, fewer joins needed

#### 3. Column-Oriented Storage

**3.1 The Idea Behind Column-Oriented Storage**
- Row-oriented storage: all columns of a row stored together
- Column-oriented storage: all values from one column stored together
- Each column stored in separate file
- Benefits for analytics:
  - Only query columns that are needed
  - Efficient compression (similar values adjacent)
  - Vectorized processing (operations on vectors)

**3.2 Column Compression**
- Compression techniques:
  - Bitmap encoding for low cardinality
  - Run-length encoding
  - Delta encoding
  - Dictionary compression

**3.3 Sort Order in Column Storage**
- Can sort by any column(s)
- Multiple sort orders: replicated data with different sort orders
- Materialized views: pre-computed aggregations

**3.4 Writing to Column-Oriented Storage**
- Challenge: update-in-place difficult
- Solution: LSM-tree approach
  - Writes go to in-memory store
  - Periodically merged with column files
  - Reads merge in-memory + on-disk

**3.5 Aggregation: Data Cubes and Materialized Views**
- Materialized views: pre-computed query results
- Data cube: multidimensional view
- Trade-offs: faster queries vs storage space vs staleness

---

## SECTION 2: WHATSAPP CHANNEL POST FORMAT
*Ready to copy-paste for your WhatsApp channel*

---

📚 **Designing Data-Intensive Apps - Chapter 3: Storage & Retrieval** 📚

---

🔍 **KEY CONCEPTS:**

**1. Storage Engines**
• Hash Indexes - O(1) lookups, memory-dependent
• LSM-Trees - Write-optimized, excellent for high write throughput
• B-Trees - Read-optimized, industry standard (O(log n))

**2. Core Trade-offs**
✅ LSM-Trees: Fast writes, better compression, slower reads
✅ B-Trees: Fast reads, predictable, slower writes

**3. Column-Oriented Storage**
📊 Optimized for analytics (OLAP)
📊 Stores columns separately vs rows
📊 Great compression & vectorized processing

**4. Indexing Strategies**
📑 Primary indexes (on primary key)
📑 Secondary indexes (on other columns)
📑 Clustered vs non-clustered indexes
📑 Multi-column indexes

**5. OLTP vs OLAP**
⚡ OLTP: Many small, fast transactions
📈 OLAP: Few complex analytical queries

---

💡 **KEY TAKEAWAYS:**

1. **Hash Indexes** - Simple but limited to exact lookups
2. **LSM-Trees** - Use memtable + SSTables, great for writes
3. **B-Trees** - Balanced trees with pages, excellent for reads
4. **Column Storage** - Perfect for analytics workloads
5. **Index Selection** - Critical for query performance

---

🔧 **PRACTICAL INSIGHTS:**

• B-Trees use WAL (Write-Ahead Log) for durability
• LSM-Trees use compaction to merge segments
• Column stores compress similar values efficiently
• Materialized views speed up common queries

---

📖 **Real-world applications:**
- LSM-Trees: Cassandra, LevelDB, RocksDB
- B-Trees: PostgreSQL, MySQL, Oracle
- Column Stores: BigQuery, Redshift, Snowflake

---

#DataIntensiveApps #DatabaseDesign #StorageEngines #LSMTrees #BTrees #DatabaseIndexing #OLTP #OLAP #SystemDesign

---

