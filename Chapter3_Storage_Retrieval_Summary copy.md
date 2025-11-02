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

**Hash Index Visual Diagrams:**

```
┌─────────────────────────────────────────────────────────────┐
│                    Hash Index Structure                      │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  IN-MEMORY HASH MAP:                                        │
│  ┌──────────────────────────────────────┐                  │
│  │ Key      │ Byte Offset               │                  │
│  ├──────────────────────────────────────┤                  │
│  │ "apple"  │ → 0                       │                  │
│  │ "banana" │ → 64                      │                  │
│  │ "cherry" │ → 128                     │                  │
│  │ "date"   │ → 192                     │                  │
│  └──────────────────────────────────────┘                  │
│                                                             │
│  ON-DISK DATA FILE:                                         │
│  ┌──────────────────────────────────────┐                  │
│  │ Byte 0:    apple:red                 │                  │
│  │ Byte 64:   banana:yellow             │                  │
│  │ Byte 128:  cherry:red                │                  │
│  │ Byte 192:  date:brown                │                  │
│  └──────────────────────────────────────┘                  │
│                                                             │
│  LOOKUP PROCESS:                                            │
│  1. Query: Get value for key "banana"                       │
│  2. Hash map lookup: "banana" → 64                          │
│  3. Read from file at offset 64                             │
│  4. Return: "banana:yellow"                                 │
│                                                             │
│  Performance: O(1) - Constant time lookup!                 │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│              Hash Index Write Operation                     │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  WRITE: Set key="grape" value="purple"                     │
│                                                             │
│  STEP 1: Append to file (only append, never update)         │
│  ┌──────────────────────────────────────┐                  │
│  │ Data File (Append-only)               │                  │
│  │ ...                                   │                  │
│  │ Byte 192: date:brown                 │                  │
│  │ Byte 256: grape:purple ← NEW         │                  │
│  └──────────────────────────────────────┘                  │
│                                                             │
│  STEP 2: Update hash map                                    │
│  ┌──────────────────────────────────────┐                  │
│  │ Hash Map (In-Memory)                  │                  │
│  │ "apple"  → 0                         │                  │
│  │ "banana" → 64                        │                  │
│  │ "cherry" → 128                       │                  │
│  │ "date"   → 192                       │                  │
│  │ "grape"  → 256 ← ADDED               │                  │
│  └──────────────────────────────────────┘                  │
│                                                             │
│  Why Append-Only?                                           │
│  • Sequential writes (fast!)                               │
│  • Crash recovery simpler                                 │
│  • Old values remain (for snapshots)                       │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│            Hash Index Limitations and Challenges            │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  1. MEMORY CONSTRAINT:                                     │
│  ┌──────────────────────────────────────┐                  │
│  │ Hash map must fit in RAM              │                  │
│  │                                        │                  │
│  │ 1 billion keys × 8 bytes = 8 GB       │                  │
│  │                                        │                  │
│  │ ✗ Can't scale beyond RAM size        │                  │
│  └──────────────────────────────────────┘                  │
│                                                             │
│  2. RANGE QUERIES:                                         │
│  ┌──────────────────────────────────────┐                  │
│  │ Query: Get all keys from "a" to "m"  │                  │
│  │                                        │                  │
│  │ Hash map: No ordering!                │                  │
│  │ Must scan all keys:                   │                  │
│  │ • "apple"  ✓                          │                  │
│  │ • "banana" ✗                          │                  │
│  │ • "cherry" ✗                          │                  │
│  │ • "date"   ✗                          │                  │
│  │ • ... check every key ...            │                  │
│  │                                        │                  │
│  │ ✗ Very inefficient!                  │                  │
│  └──────────────────────────────────────┘                  │
│                                                             │
│  3. DELETION (Tombstones):                                 │
│  ┌──────────────────────────────────────┐                  │
│  │ Delete key "banana":                  │                  │
│  │                                        │                  │
│  │ File: ...banana:yellow...             │                  │
│  │       ...banana:DELETED... ← Append   │                  │
│  │                                        │                  │
│  │ Hash Map:                              │                  │
│  │ "banana" → Byte 256 (DELETED marker)  │                  │
│  │                                        │                  │
│  │ Compaction needed to reclaim space    │                  │
│  └──────────────────────────────────────┘                  │
│                                                             │
│  4. CRASH RECOVERY:                                        │
│  ┌──────────────────────────────────────┐                  │
│  │ After crash, hash map lost!           │                  │
│  │                                        │                  │
│  │ Solution: Rebuild by scanning file    │                  │
│  │                                        │                  │
│  │ File: 0:apple:red                     │                  │
│  │      64:banana:yellow                 │                  │
│  │      128:cherry:red                   │                  │
│  │      ...                              │                  │
│  │                                        │                  │
│  │ Rebuild hash map:                     │                  │
│  │ "apple" → 0                           │                  │
│  │ "banana" → 64                         │                  │
│  │ "cherry" → 128                        │                  │
│  │ ...                                   │                  │
│  │                                        │                  │
│  │ ⚠ Slow for large files!              │                  │
│  └──────────────────────────────────────┘                  │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│            Hash Index vs Other Index Types                   │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  COMPARISON:                                                │
│  ┌──────────────────────────────────────────────────┐     │
│  │ Feature        │ Hash Index │ B-Tree │ LSM-Tree │     │
│  ├────────────────┼────────────┼────────┼──────────┤     │
│  │ Lookup Speed   │ O(1) ✓✓    │ O(log n)│ O(log n)│     │
│  │ Range Query    │ ✗ Slow     │ ✓ Fast  │ ✓ Fast   │     │
│  │ Memory Need    │ High       │ Medium  │ Low      │     │
│  │ Write Speed    │ Fast       │ Medium  │ Very Fast│     │
│  │ Update Support │ Limited    │ ✓ Good  │ ✓ Good   │     │
│  └────────────────┴────────────┴────────┴──────────┘     │
│                                                             │
│  USE CASES:                                                 │
│  • Hash Index:                                             │
│    ✓ Exact key lookups                                     │
│    ✓ In-memory databases                                   │
│    ✓ Small datasets                                        │
│    ✗ Not for analytics                                     │
│                                                             │
│  • B-Tree / LSM-Tree:                                      │
│    ✓ Range queries                                         │
│    ✓ Large datasets                                        │
│    ✓ Production databases                                  │
└─────────────────────────────────────────────────────────────┘
```

**Key Concepts:**
- **Hash Indexes**:
  - In-memory hash map pointing to byte offsets
  - Keys mapped to byte offsets in data file
  - Fast O(1) lookups for exact key matches
  
- **Limitations**:
  - Hash map must fit in memory
  - Range queries inefficient (must scan all keys)
  - Hash collisions need handling
  
- **Implementation Considerations**:
  - File format (binary vs text)
  - Deleting records (tombstones - append deletion marker)
  - Crash recovery (rebuild hash map by scanning file)
  - Partially written records (need to handle crashes)
  - Compression (can compress values)
  
- **When to Use**:
  - Exact key lookups only
  - Small to medium datasets (memory constraint)
  - High write throughput
  - Not suitable for range queries or analytics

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

**Secondary Indexes and Indexing Strategies Visual Diagrams:**

```
┌─────────────────────────────────────────────────────────────┐
│                    Primary vs Secondary Index               │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  PRIMARY INDEX (On Primary Key):                           │
│  ┌──────────────────────────────────────┐                 │
│  │ Key (ID)    │ Row Data                 │                 │
│  ├──────────────────────────────────────┤                 │
│  │ 1           │ [Alice, 25, USA, ...]     │                 │
│  │ 2           │ [Bob, 30, UK, ...]       │                 │
│  │ 3           │ [Charlie, 28, USA, ...]  │                 │
│  └──────────────────────────────────────┘                 │
│                                                             │
│  SECONDARY INDEX (On Email Column):                        │
│  ┌──────────────────────────────────────┐                 │
│  │ Key (Email)  │ Row ID (Reference)     │                 │
│  ├──────────────────────────────────────┤                 │
│  │ alice@x.com │ → 1                     │                 │
│  │ bob@y.com    │ → 2                     │                 │
│  │ charlie@z.com│ → 3                    │                 │
│  └──────────────────────────────────────┘                 │
│                                                             │
│  QUERY: Find user by email "bob@y.com"                      │
│  1. Secondary index lookup: "bob@y.com" → Row ID 2         │
│  2. Use Row ID 2 to lookup in primary index                │
│  3. Return: [Bob, 30, UK, ...]                              │
│                                                             │
│  Note: Secondary index points to primary key (row location) │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│              Clustered vs Non-Clustered Index                │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  CLUSTERED INDEX (Row-Oriented Storage):                    │
│  ┌──────────────────────────────────────┐                 │
│  │ Index Key │ Complete Row Data         │                 │
│  ├──────────────────────────────────────┤                 │
│  │ ID: 1     │ [ID=1, Name=Alice, Age=25]│                 │
│  │ ID: 2     │ [ID=2, Name=Bob, Age=30]  │                 │
│  │ ID: 3     │ [ID=3, Name=Charlie, Age=28]│               │
│  └──────────────────────────────────────┘                 │
│                                                             │
│  Query: SELECT * WHERE ID = 2                               │
│  • Lookup in index, get complete row directly              │
│  • No extra lookup needed!                                  │
│  • ✓ Faster (one read)                                     │
│  • ✗ More storage (data duplicated in index)                │
│                                                             │
│  NON-CLUSTERED INDEX (Index Stores Row ID):                │
│  ┌──────────────────────────────────────┐                 │
│  │ Index Key │ Row ID (Pointer)          │                 │
│  ├──────────────────────────────────────┤                 │
│  │ Name: Alice│ → Row ID: 1               │                 │
│  │ Name: Bob  │ → Row ID: 2               │                 │
│  │ Name: Charlie│ → Row ID: 3              │                 │
│  └──────────────────────────────────────┘                 │
│                      │                                       │
│                      ▼ Follow pointer                       │
│  ┌──────────────────────────────────────┐                 │
│  │ Row ID │ Complete Row Data           │                 │
│  ├──────────────────────────────────────┤                 │
│  │ 1      │ [ID=1, Name=Alice, Age=25]   │                 │
│  │ 2      │ [ID=2, Name=Bob, Age=30]     │                 │
│  │ 3      │ [ID=3, Name=Charlie, Age=28] │                 │
│  └──────────────────────────────────────┘                 │
│                                                             │
│  Query: SELECT * WHERE Name = 'Bob'                         │
│  • Lookup in index: "Bob" → Row ID 2                       │
│  • Follow pointer to Row ID 2                               │
│  • Read complete row                                         │
│  • ⚠ Two reads (index + data)                               │
│  • ✓ Less storage (no data duplication)                      │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│              Covering Index (Index-Only Scan)               │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  PROBLEM: Multiple Index Lookups                            │
│  Query: SELECT name, age WHERE city = 'NYC'                 │
│                                                             │
│  Without Covering Index:                                    │
│  ┌──────────────────────────────────────┐                 │
│  │ 1. Lookup in city index               │                 │
│  │    "NYC" → Row IDs [1, 5, 8]          │                 │
│  ├──────────────────────────────────────┤                 │
│  │ 2. For each Row ID:                    │                 │
│  │    Read full row to get name, age      │                 │
│  │    Row 1: [ID=1, name=Alice, age=25...]│               │
│  │    Row 5: [ID=5, name=Bob, age=30...] │                 │
│  │    Row 8: [ID=8, name=Charlie, age=28...]│               │
│  └──────────────────────────────────────┘                 │
│  • Multiple disk reads (slow!)                              │
│                                                             │
│  SOLUTION: Covering Index                                   │
│  ┌──────────────────────────────────────┐                 │
│  │ City Index (includes name, age)        │                 │
│  ├──────────────────────────────────────┤                 │
│  │ Key: NYC │ Row ID │ Name  │ Age        │                 │
│  │          │ 1      │ Alice │ 25        │                 │
│  │          │ 5      │ Bob   │ 30        │                 │
│  │          │ 8      │ Charlie│ 28       │                 │
│  └──────────────────────────────────────┘                 │
│                                                             │
│  Query: SELECT name, age WHERE city = 'NYC'                  │
│  • Single index lookup - get all data!                      │
│  • No need to read actual rows                              │
│  • ✓ Much faster (one read)                                 │
│  • ✗ Larger index (stores extra columns)                   │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                    Multi-Column Index                       │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  INDEX ON (last_name, first_name):                          │
│                                                             │
│  ┌──────────────────────────────────────┐                 │
│  │ Last Name │ First Name │ Row ID      │                 │
│  ├──────────────────────────────────────┤                 │
│  │ Brown     │ Alice      │ 1           │                 │
│  │ Brown     │ Bob        │ 2           │                 │
│  │ Smith     │ Alice      │ 3           │                 │
│  │ Smith     │ Charlie    │ 4           │                 │
│  │ Wilson    │ David      │ 5           │                 │
│  └──────────────────────────────────────┘                 │
│                                                             │
│  QUERY PATTERNS:                                            │
│                                                             │
│  1. WHERE last_name = 'Smith' ✓                             │
│     • Can use index efficiently                            │
│                                                             │
│  2. WHERE last_name = 'Smith' AND first_name = 'Alice' ✓    │
│     • Can use index efficiently                            │
│                                                             │
│  3. WHERE first_name = 'Alice' ✗                            │
│     • Index sorted by (last_name, first_name)               │
│     • Can't efficiently find just first_name                │
│     • Must scan entire index!                               │
│                                                             │
│  KEY INSIGHT: Order matters!                                │
│  • Index on (A, B) is good for:                            │
│    ✓ Querying A                                             │
│    ✓ Querying A and B                                       │
│    ✗ Querying just B (less efficient)                       │
│                                                             │
│  SOLUTION for B queries: Create separate index on B        │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│            Non-Unique Index (Multiple Values)                │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  EXAMPLE: Index on "City" column                            │
│  (Multiple rows can have same city)                         │
│                                                             │
│  Data Table:                                                │
│  ┌──────┬──────────┬────────┐                              │
│  │ ID   │ Name     │ City   │                              │
│  ├──────┼──────────┼────────┤                              │
│  │ 1    │ Alice    │ NYC    │                              │
│  │ 2    │ Bob      │ SF     │                              │
│  │ 3    │ Charlie  │ NYC    │                              │
│  │ 4    │ David    │ NYC    │                              │
│  │ 5    │ Eve      │ SF     │                              │
│  └──────┴──────────┴────────┘                              │
│                                                             │
│  City Index (Non-Unique):                                   │
│  ┌──────────────────────────────────────┐                 │
│  │ City │ Row IDs (List)                  │                 │
│  ├──────────────────────────────────────┤                 │
│  │ NYC  │ → [1, 3, 4]                     │                 │
│  │ SF   │ → [2, 5]                        │                 │
│  └──────────────────────────────────────┘                 │
│                                                             │
│  Query: SELECT * WHERE city = 'NYC'                         │
│  1. Lookup "NYC" in index → [1, 3, 4]                      │
│  2. Read rows with IDs 1, 3, 4                             │
│  3. Return: Alice, Charlie, David                           │
│                                                             │
│  Implementation Options:                                    │
│  • Append Row IDs to same index entry                       │
│  • Separate entries for each value                         │
│  • Use B-Tree (can store lists at leaf nodes)              │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│              Full-Text Search Index (Lucene-style)          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  DOCUMENT 1: "The quick brown fox"                         │
│  DOCUMENT 2: "A quick red fox"                              │
│  DOCUMENT 3: "The brown dog"                                │
│                                                             │
│  INVERTED INDEX (Term Dictionary):                         │
│  ┌──────────────────────────────────────┐                 │
│  │ Term    │ Document IDs                │                 │
│  ├──────────────────────────────────────┤                 │
│  │ "the"   │ → [1, 3]                    │                 │
│  │ "quick" │ → [1, 2]                    │                 │
│  │ "brown" │ → [1, 3]                    │                 │
│  │ "fox"   │ → [1, 2]                    │                 │
│  │ "red"   │ → [2]                       │                 │
│  │ "dog"   │ → [3]                       │                 │
│  └──────────────────────────────────────┘                 │
│                                                             │
│  Query: "quick fox"                                         │
│  1. Lookup "quick" → [1, 2]                                │
│  2. Lookup "fox" → [1, 2]                                  │
│  3. Intersection: [1, 2] (both contain both terms)         │
│  4. Rank by relevance (frequency, position, etc.)            │
│                                                             │
│  Features:                                                  │
│  • Handles typos (fuzzy matching)                           │
│  • Ranking algorithms                                       │
│  • Phrase matching                                          │
│  • Similar to SSTable structure (sorted terms)             │
└─────────────────────────────────────────────────────────────┘
```

**Key Concepts:**
- **Secondary Indexes**:
  - Index on non-key columns
  - Key-value indexes: key -> list of row IDs
  - Non-unique indexes create value -> row ID mapping
  
- **Storing Values Within Index**:
  - **Clustered index**: Stores row data in index (faster reads, more storage)
  - **Non-clustered index**: Stores row ID reference (less storage, extra lookup)
  - **Covering index**: Includes some columns in index (index-only scan - very fast)
  - Trade-off: Faster queries vs slower writes vs storage space
  
- **Multi-Column Indexes**:
  - Concatenated index (index on (A, B))
  - Order matters: Can efficiently query (A) or (A, B)
  - Less efficient for querying just (B)
  - Reverse index for bidirectional queries
  
- **Full-Text Search and Fuzzy Indexes**:
  - Lucene uses term dictionary similar to SSTable
  - Inverted index: term -> list of document IDs
  - Supports typos and fuzzy queries
  - Ranking algorithms for relevance
  
- **Everything in Memory**:
  - RAMCloud: In-memory key-value store
  - VoltDB: In-memory database
  - Anti-caching: Evict least recently used to disk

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

**Column-Oriented Storage Visual Diagrams:**

```
┌─────────────────────────────────────────────────────────────┐
│        Row-Oriented vs Column-Oriented Storage              │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ROW-ORIENTED STORAGE (Traditional)                         │
│  ┌─────────────────────────────────────────┐              │
│  │  File: table.dat                         │              │
│  │                                           │              │
│  │  Row 1: [ID=1, Name=Alice, Age=25, ...]  │              │
│  │  Row 2: [ID=2, Name=Bob, Age=30, ...]    │              │
│  │  Row 3: [ID=3, Name=Alice, Age=28, ...]  │              │
│  │  Row 4: [ID=4, Name=Charlie, Age=25, ...]│              │
│  │                                           │              │
│  │  ✓ All columns together                  │              │
│  │  ✓ Good for: OLTP workloads               │              │
│  │  ✓ Fast: Fetch entire row                 │              │
│  │  ✗ Slow: Aggregate operations             │              │
│  └─────────────────────────────────────────┘              │
│                                                             │
│  COLUMN-ORIENTED STORAGE (Analytics)                       │
│  ┌──────────────┬──────────────┬──────────────┐           │
│  │ File: id.col │ File:name.col│ File: age.col│           │
│  │              │              │              │           │
│  │ [1,          │ [Alice,      │ [25,         │           │
│  │  2,          │  Bob,        │  30,         │           │
│  │  3,          │  Alice,      │  28,         │           │
│  │  4]          │  Charlie]     │  25]         │           │
│  │              │              │              │           │
│  │ ✓ Columns    │ ✓ Columns    │ ✓ Columns    │           │
│  │   separate    │   separate    │   separate    │           │
│  └──────────────┴──────────────┴──────────────┘           │
│                                                             │
│  Query: SELECT AVG(age) FROM table                          │
│  • Row-oriented: Read all rows, extract age → Slow          │
│  • Column-oriented: Read only age column → Fast!           │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│              Column Compression Techniques                   │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  1. DICTIONARY COMPRESSION                                  │
│  Original:                                                   │
│  ["USA", "USA", "UK", "USA", "UK", "USA", "USA"]           │
│                                                             │
│  Dictionary:                                                 │
│  0 → "USA"                                                  │
│  1 → "UK"                                                   │
│                                                             │
│  Compressed:                                                 │
│  [0, 0, 1, 0, 1, 0, 0] ← Much smaller!                     │
│                                                             │
│  2. RUN-LENGTH ENCODING                                     │
│  Original: [25, 25, 25, 28, 30, 30, 30, 30]                │
│                                                             │
│  Compressed:                                                │
│  [(25, 3), (28, 1), (30, 4)]                               │
│    ↑         ↑        ↑                                     │
│   value   value   value                                     │
│  count   count   count                                      │
│                                                             │
│  3. BITMAP ENCODING (Low Cardinality)                      │
│  Column: [Red, Blue, Red, Green, Red, Blue]                │
│                                                             │
│  Bitmap:                                                     │
│  Red:   [1, 0, 1, 0, 1, 0]                                 │
│  Blue:  [0, 1, 0, 0, 0, 1]                                 │
│  Green: [0, 0, 0, 1, 0, 0]                                 │
│                                                             │
│  4. DELTA ENCODING                                          │
│  Original: [1000, 1003, 1001, 1005, 1004]                  │
│                                                             │
│  Delta: [1000, +3, -2, +4, -1]                             │
│         ↑      ↑    ↑    ↑    ↑                            │
│       base  diff diff diff diff                             │
│                                                             │
│  Why Compression Works:                                     │
│  • Similar values adjacent (sorted columns)                 │
│  • Same values repeated (low cardinality)                   │
│  • Small deltas (sorted numeric data)                       │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│              Column Store Query Execution                   │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Query: SELECT SUM(sales) WHERE region='USA'                │
│                                                             │
│  ROW-ORIENTED APPROACH:                                     │
│  ┌──────────────────────────────────┐                     │
│  │ Read entire row 1                 │                     │
│  │ [ID=1, region=USA, sales=100, ...]│                     │
│  │ Extract region, check, sum sales  │                     │
│  ├──────────────────────────────────┤                     │
│  │ Read entire row 2                 │                     │
│  │ [ID=2, region=UK, sales=200, ...] │                     │
│  │ Extract region, skip (UK≠USA)    │                     │
│  ├──────────────────────────────────┤                     │
│  │ Read entire row 3...              │                     │
│  │ ... millions of rows ...          │                     │
│  │ Result: SLOW (reads everything)   │                     │
│  └──────────────────────────────────┘                     │
│                                                             │
│  COLUMN-ORIENTED APPROACH:                                  │
│  ┌──────────────┐  ┌──────────────┐                       │
│  │ region.col   │  │ sales.col    │                       │
│  │ [USA,        │  │ [100,        │                       │
│  │  UK,         │  │  200,        │                       │
│  │  USA,        │  │  150,        │                       │
│  │  ...]        │  │  ...]        │                       │
│  └──────┬───────┘  └──────┬───────┘                       │
│         │                 │                                 │
│         ▼ Filter          │                                 │
│  ┌──────────────┐         │                                 │
│  │ [1, 0, 1, ...]│ ← Positions where region='USA'        │
│  └──────┬───────┘         │                                 │
│         │                 │                                 │
│         └─────────┬───────┘                                 │
│                   ▼                                         │
│         ┌───────────────────┐                              │
│         │ Sum only positions │                              │
│         │ where filter = true│                              │
│         │ Result: FAST!      │                              │
│         └───────────────────┘                              │
│                                                             │
│  Advantages:                                                │
│  • Only reads columns needed                                │
│  • Vectorized operations (process arrays)                   │
│  • Better cache utilization                                 │
│  • SIMD instructions (CPU optimization)                     │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│          Sort Order in Column Storage                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ORIGINAL DATA (Unsorted):                                  │
│  ┌──────┬─────────┬──────┬──────────┐                     │
│  │ ID   │ Product │ Date │ Sales    │                     │
│  ├──────┼─────────┼──────┼──────────┤                     │
│  │ 1    │ Laptop  │ Jan  │ $1000    │                     │
│  │ 2    │ Phone   │ Mar  │ $500     │                     │
│  │ 3    │ Tablet  │ Jan  │ $800     │                     │
│  │ 4    │ Laptop  │ Feb  │ $1200    │                     │
│  │ 5    │ Phone   │ Jan  │ $600     │                     │
│  └──────┴─────────┴──────┴──────────┘                     │
│                                                             │
│  SORTED BY DATE (Single Sort Order):                        │
│  ┌──────┬─────────┬──────┬──────────┐                     │
│  │ ID   │ Product │ Date │ Sales    │                     │
│  ├──────┼─────────┼──────┼──────────┤                     │
│  │ 1    │ Laptop  │ Jan  │ $1000    │                     │
│  │ 3    │ Tablet  │ Jan  │ $800     │                     │
│  │ 5    │ Phone   │ Jan  │ $600     │                     │
│  │ 4    │ Laptop  │ Feb  │ $1200    │                     │
│  │ 2    │ Phone   │ Mar  │ $500     │                     │
│  └──────┴─────────┴──────┴──────────┘                     │
│                                                             │
│  MULTIPLE SORT ORDERS (Replication):                       │
│                                                             │
│  Version 1: Sorted by Date                                 │
│  ┌──────┬─────────┬──────┬──────────┐                     │
│  │ ID   │ Product │ Date │ Sales    │                     │
│  │ (sorted by Date for date range queries)                │
│  └──────┴─────────┴──────┴──────────┘                     │
│                                                             │
│  Version 2: Sorted by Product                              │
│  ┌──────┬─────────┬──────┬──────────┐                     │
│  │ ID   │ Product │ Date │ Sales    │                     │
│  │ (sorted by Product for product queries)                │
│  └──────┴─────────┴──────┴──────────┘                     │
│                                                             │
│  Benefits:                                                  │
│  • Choose best sort order for query                         │
│  • Range queries very efficient                             │
│  • Compression works better (sorted = similar values)        │
│                                                             │
│  Trade-off: More storage (data replicated)                 │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│          Writing to Column-Oriented Storage                 │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  CHALLENGE: Update-in-place is difficult                    │
│  Problem: Can't easily update one row (scattered across files)│
│                                                             │
│  SOLUTION: LSM-Tree Approach                                │
│                                                             │
│  WRITE PATH:                                                │
│  ┌─────────────────────────────────────┐                   │
│  │ 1. New Write Request                 │                   │
│  │    INSERT INTO sales VALUES (...)    │                   │
│  └───────────────┬─────────────────────┘                   │
│                  │                                           │
│                  ▼                                           │
│  ┌─────────────────────────────────────┐                   │
│  │ 2. Write to In-Memory Store         │                   │
│  │    (Row-oriented, fast writes)       │                   │
│  │    ┌────────────────────────┐       │                   │
│  │    │ In-Memory Buffer        │       │                   │
│  │    │ Row 1: [id, name, age]  │       │                   │
│  │    │ Row 2: [id, name, age]  │       │                   │
│  │    └────────────────────────┘       │                   │
│  └───────────────┬─────────────────────┘                   │
│                  │                                           │
│                  │ When buffer fills up                      │
│                  ▼                                           │
│  ┌─────────────────────────────────────┐                   │
│  │ 3. Sort and Convert to Columns      │                   │
│  │    Extract columns, sort            │                   │
│  └───────────────┬─────────────────────┘                   │
│                  │                                           │
│                  ▼                                           │
│  ┌─────────────────────────────────────┐                   │
│  │ 4. Write to Column Files            │                   │
│  │    id.col │ name.col │ age.col      │                   │
│  └─────────────────────────────────────┘                   │
│                                                             │
│  READ PATH:                                                 │
│  ┌─────────────────────────────────────┐                   │
│  │ Query Request                        │                   │
│  └───────────────┬─────────────────────┘                   │
│                  │                                           │
│          ┌───────┴───────┐                                 │
│          │               │                                   │
│  ┌───────▼────┐  ┌───────▼────┐                           │
│  │ In-Memory │  │ Column     │                           │
│  │ Buffer    │  │ Files      │                           │
│  └───────┬────┘  └───────┬────┘                           │
│          │               │                                   │
│          └───────┬───────┘                                   │
│                  ▼                                           │
│  ┌─────────────────────────────────────┐                   │
│  │ Merge Results                        │                   │
│  │ Return combined data                 │                   │
│  └─────────────────────────────────────┘                   │
│                                                             │
│  Key Points:                                                │
│  • Writes: Fast (append to in-memory buffer)                │
│  • Reads: Merge in-memory + on-disk                         │
│  • Background: Periodically flush to column files           │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│        Materialized Views and Data Cubes                     │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  PROBLEM: Expensive aggregations                            │
│  Query: SELECT region, SUM(sales) GROUP BY region           │
│  • Must scan millions of rows                              │
│  • Very slow                                                │
│                                                             │
│  SOLUTION: Materialized View                               │
│                                                             │
│  Original Table:                                            │
│  ┌──────┬────────┬──────────┐                             │
│  │ ID   │ Region │ Sales    │                             │
│  ├──────┼────────┼──────────┤                             │
│  │ 1    │ USA    │ $1000    │                             │
│  │ 2    │ UK     │ $500     │                             │
│  │ 3    │ USA    │ $800     │                             │
│  │ 4    │ UK     │ $600     │                             │
│  │ ...  │ ...    │ ...      │                             │
│  └──────┴────────┴──────────┘                             │
│                                                             │
│  Materialized View (Pre-computed):                          │
│  ┌────────┬──────────────┐                                │
│  │ Region │ Total Sales  │                                │
│  ├────────┼──────────────┤                                │
│  │ USA    │ $2,500,000   │ ← Pre-calculated!              │
│  │ UK     │ $1,200,000   │                                │
│  │ EU     │ $3,100,000   │                                │
│  └────────┴──────────────┘                                │
│                                                             │
│  Query now: SELECT * FROM sales_by_region                   │
│  • Returns instantly!                                       │
│  • No aggregation needed                                   │
│                                                             │
│  DATA CUBE (Multi-dimensional):                            │
│  ┌─────────────────────────────────────┐                  │
│  │         Time Dimension               │                  │
│  │     Jan    Feb    Mar                │                  │
│  │  ┌─────┬─────┬─────┐               │                  │
│  │U │ 100 │ 150 │ 200 │ USA             │                  │
│  │S │─────┼─────┼─────┤               │                  │
│  │A │ 80  │ 120 │ 180 │                 │                  │
│  │  ├─────┼─────┼─────┤ Region         │                  │
│  │U │ 90  │ 110 │ 160 │ UK              │                  │
│  │K │─────┼─────┼─────┤               │                  │
│  │  │ 70  │ 100 │ 140 │                 │                  │
│  │  └─────┴─────┴─────┘               │                  │
│  │   Product Dimension                 │                  │
│  │   (Laptop, Phone)                    │                  │
│  └─────────────────────────────────────┘                  │
│                                                             │
│  Benefits:                                                  │
│  • Instant queries for pre-computed dimensions             │
│  • Can drill down or roll up                                │
│  • Perfect for dashboards and reports                       │
│                                                             │
│  Trade-offs:                                                │
│  • Storage space (more data to store)                      │
│  • Staleness (needs refresh)                                │
│  • Maintenance overhead                                     │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│              OLTP vs OLAP Architecture                       │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  OLTP SYSTEM (Transaction Processing)                        │
│  ┌──────────────────────────────────┐                      │
│  │  Application (E-commerce)        │                      │
│  │  • Add to cart                   │                      │
│  │  • Place order                   │                      │
│  │  • Update inventory              │                      │
│  └──────────────┬───────────────────┘                      │
│                 │                                           │
│                 ▼                                           │
│  ┌──────────────────────────────────┐                      │
│  │  OLTP Database (Row-Oriented)     │                      │
│  │  • Optimized for writes           │                      │
│  │  • Indexes for fast lookups        │                      │
│  │  • Normalized schema              │                      │
│  │  • MySQL, PostgreSQL              │                      │
│  └──────────────────────────────────┘                      │
│                                                             │
│  ETL PROCESS (Extract, Transform, Load)                     │
│                 │                                           │
│                 ▼                                           │
│  ┌──────────────────────────────────┐                      │
│  │  Data Warehouse (Column-Oriented) │                      │
│  │  • Optimized for reads            │                      │
│  │  • Denormalized schema            │                      │
│  │  • Columnar storage              │                      │
│  │  • BigQuery, Redshift, Snowflake │                      │
│  └──────────────┬───────────────────┘                      │
│                 │                                           │
│                 ▼                                           │
│  ┌──────────────────────────────────┐                      │
│  │  Analytics Tools                  │                      │
│  │  • Business Intelligence          │                      │
│  │  • Reporting                      │                      │
│  │  • Data Science                   │                      │
│  └──────────────────────────────────┘                      │
│                                                             │
│  Why Separate?                                              │
│  • OLTP: Fast transactions, small queries                  │
│  • OLAP: Slow queries OK, large aggregations               │
│  • Different optimization strategies                       │
│  • Avoid impacting production system                       │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│              Star Schema vs Snowflake Schema                 │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  STAR SCHEMA:                                               │
│                                                             │
│                    ┌─────────────┐                         │
│                    │  FACT TABLE │                         │
│                    │   (Sales)   │                         │
│                    │             │                         │
│                    │ sale_id     │                         │
│                    │ product_id  │                         │
│                    │ customer_id │                         │
│                    │ date_id     │                         │
│                    │ amount      │                         │
│                    └───┬─┬─┬─┬───┘                         │
│                        │ │ │ │                             │
│        ┌────────────────┘ │ │ ┌────────────────┐        │
│        │                   │ │ │                │        │
│   ┌────▼────┐        ┌────▼───▼┐        ┌────▼───┐      │
│   │Product  │        │Customer │        │ Date   │      │
│   │Dimension│        │Dimension│        │Dimension│      │
│   │         │        │         │        │         │      │
│   │prod_id  │        │cust_id  │        │date_id  │      │
│   │name     │        │name     │        │date     │      │
│   │category │        │city     │        │month    │      │
│   └─────────┘        └─────────┘        └─────────┘      │
│                                                             │
│  SNOWFLAKE SCHEMA:                                         │
│                    ┌─────────────┐                         │
│                    │  FACT TABLE │                         │
│                    │   (Sales)   │                         │
│                    └───┬─┬─┬─┬───┘                         │
│                        │ │ │ │                             │
│                   ┌─────┘ │ │ ┌─────┐                    │
│                   │        │ │ │     │                    │
│              ┌────▼───┐   │ │ │ ┌───▼───┐               │
│              │Product │   │ │ │ │Customer│               │
│              │Dimension│   │ │ │ │Dimension│               │
│              └────┬───┘   │ │ │ └───┬───┘               │
│                   │        │ │ │     │                    │
│              ┌────▼───┐   │ │ │ ┌───▼───┐               │
│              │Category │   │ │ │ │Country │               │
│              │Dimension│   │ │ │ │Dimension│               │
│              └─────────┘   │ │ │ └───────┘               │
│                            │ │ │                          │
│                       ┌────▼───▼┐                        │
│                       │ Date     │                        │
│                       │ Dimension │                        │
│                       └──────────┘                        │
│                                                             │
│  Differences:                                               │
│  • Star: Denormalized (fewer joins)                        │
│  • Snowflake: Normalized (more joins, less storage)        │
│  • Star: Simpler, faster queries                           │
│  • Snowflake: More complex, less redundancy                │
└─────────────────────────────────────────────────────────────┘
```

**Key Concepts:**
- **Column-Oriented Storage**:
  - All values from one column stored together
  - Each column stored in separate file
  - Benefits for analytics:
    - Only query columns that are needed
    - Efficient compression (similar values adjacent)
    - Vectorized processing (operations on vectors)
  
- **Column Compression Techniques**:
  - **Dictionary compression**: Replace repeated strings with IDs
  - **Run-length encoding**: Compress sequences of same values
  - **Bitmap encoding**: For low cardinality columns (few unique values)
  - **Delta encoding**: Store differences instead of absolute values
  
- **Sort Order in Column Storage**:
  - Can sort by any column(s)
  - Multiple sort orders: replicated data with different sort orders
  - Benefits: Range queries very efficient, better compression
  
- **Writing to Column-Oriented Storage**:
  - Challenge: Update-in-place difficult (columns in separate files)
  - Solution: LSM-tree approach
    - Writes go to in-memory store (row-oriented buffer)
    - Periodically merged with column files
    - Reads merge in-memory + on-disk
  
- **Materialized Views and Data Cubes**:
  - Materialized views: Pre-computed query results (instant queries)
  - Data cube: Multi-dimensional pre-aggregated view
  - Trade-offs: Faster queries vs storage space vs staleness
  
- **OLTP vs OLAP**:
  - OLTP: Many small transactions (row-oriented, normalized)
  - OLAP: Few complex analytical queries (column-oriented, denormalized)
  - Separate systems: ETL process moves data from OLTP to OLAP
  
- **Star vs Snowflake Schema**:
  - Star schema: Fact table + denormalized dimension tables
  - Snowflake schema: Fact table + normalized dimension tables
  - Trade-off: Simplicity vs storage efficiency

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

