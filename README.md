# Limit Order Book: baseline vs. cache-optimized

A limit order book is the core of an exchange: it holds every resting buy and sell order
and matches incoming orders against them, best price first and oldest first at the same
price.

This project builds two matching engines with identical behavior. One is written the way
you'd write it first, with ordinary STL containers. The other is laid out for the CPU cache.
Both run the same deterministic order tape, and a test checks after every event that they
produce identical trades.

The question it answers is **how much cache-friendly data-structure design buys over
idiomatic STL**. On Linux the optimized engine sustains **34.2M ops/s, 2.87× the
baseline's throughput**, and is 2.47× faster by batched timing.

## Baseline order book

`OrderBook` in `src/orderBook.h` uses three standard containers.

| Structure                                                      | Holds                                                | Why                                                                |
| -------------------------------------------------------------- | ---------------------------------------------------- | ------------------------------------------------------------------ |
| Two `std::map`s (balanced BSTs), one for bids and one for asks | One entry per price, with its total resting quantity | Prices stay sorted, so the best price is always `begin()`, in O(1) |
| A `std::list` at each price                                    | The orders at that price, oldest first               | FIFO priority, with O(1) removal from the middle on cancel         |
| An `std::unordered_map`                                        | Order ID → that order's position in its list         | Cancel and modify find an order without searching                  |

It supports three operations.

- **Add** matches against the opposite side from the best price outward, with partial
  fills. Any remainder rests on the book (`Gtc`) or is discarded (`Ioc`).
- **Cancel** removes a resting order by ID.
- **Modify** changes price, quantity or both. A quantity decrease at the same price keeps
  the order's place in line. A quantity increase or a new price moves it to the back of the
  line at the new price, and it may trade immediately. A quantity of zero is a cancel.

Every call returns a `Status`, so a refused order can be told apart from one that simply
matched nothing.

The baseline is not deliberately slow. Its cost is inherent to the containers: a heap
allocation for every resting order and every new price, and pointer chasing through
scattered memory on every match.

## Optimizations

`FastOrderBook` in `src/fastOrderBook.{h,cpp}` keeps the same behavior and changes four
things.

**1. Flat price array**

- **Problem:** the baseline finds a given price by searching a BST, in O(log n).
- **Fix:** one flat array with an index per price, giving O(1) retrieval of any price.
- **How:** `levels[(price − minPrice) / tick]` holds the first and last arena slot of the
  orders at that price, plus its total quantity.
- **Tradeoff:** the price range is fixed when the book is created. Orders outside it are
  rejected, much as real exchanges limit how far prices can move.

**2. Hierarchical bitmaps**

- **Problem:** the flat array loses the BST's quick way to find the next best price when
  the best one empties, so it would need an O(n) scan.
- **Fix:** one bitmap per side finds the next best price in O(log₆₄ n), about three steps.
- **How:** one bit per price (1 = orders waiting), stored in 64-bit words, with two summary
  layers on top where each bit is the bitwise OR of the 64 bits below it.

**3. Arena**

- **Problem:** the baseline allocates memory for every resting order, which costs time and
  scatters orders across memory.
- **Fix:** one array of order slots, allocated once at startup, so nothing allocates
  during trading.
- **How:** slots are reused through a free list as orders leave. Orders link to each other
  by 4-byte slot numbers instead of 8-byte pointers, which keeps each order at 32 bytes, two
  per 64-byte cache line.

**4. Custom hash table**

- **Problem:** the standard hash table allocates memory for every entry and follows a
  pointer on every lookup.
- **Fix:** an open-addressed table made of two flat arrays of the same length, one of order
  IDs and one of arena slots.
- **How:** a hash function gives each ID a starting position, and a collision takes the
  next free slot. IDs sit in their own array, so 8 fit in a 64-byte cache line instead of 4.
  The table has at least twice as many slots as the arena, so it is never more than half
  full and lookups are O(1) on average. Deletion uses backward shift instead of tombstones
  (see Findings).

## Performance measurement

### What is measured

- **Throughput (ops/s):** the whole tape runs with one clock read at the start and one at
  the end. This is the headline number.
- **Batched timing (ns/op):** one clock pair around every 64 operations, so the
  per-operation cost comes from a span long enough for the timer to measure accurately.
- **Per-operation percentiles:** one clock pair around every single operation.

### How

- **Order tape:** a generator produces 2M events from a fixed seed: 55% adds, 30% cancels
  and 15% modifies, with 22% of adds crossing the spread. It drives a real book while
  generating, so cancels and modifies target orders that are actually resting.
- **Warmup:** the first 10% of events run untimed so every run starts from a realistic
  book.
- **Nothing allocates inside a timed region:** events, trade output and sample storage are
  all allocated beforehand.
- **Fair comparison:** each repetition runs every engine once, back to back, so thermal and
  scheduler drift hit them equally. There are 5 repetitions, and the median is reported.
- **Where:** the `benchmark` job in `.github/workflows/ci.yml` runs `make run-bench` on
  every push, on GitHub's Linux runners with gcc at `-O3`. The figures below are runs
  on an AMD EPYC 9V74 with gcc 13.3. Runner hardware varies, so compare the ratio
  across machines rather than the absolute speed.

### Results

|               | baseline | optimized   | speedup   |
| ------------- | -------- | ----------- | --------- |
| batched ns/op | 81.8     | **33.1**    | **2.47×** |
| throughput    | 11.9M/s  | **34.2M/s** | **2.87×** |

## Findings

### 1. A flat bitmap is a trap when the best price empties

With one bit per price and no summary layers, finding the next best price after the best
one empties walks every word in between. Across a million-price range that is thousands of
loads. Under an all-aggressive tape the optimized book was **12× slower than the baseline at
p99**, because the baseline's BST finds its next price almost for free. The summary layers
cut any gap to about three steps.

|                            | p99      |
| -------------------------- | -------- |
| flat bitmap                | 2,125 ns |
| hierarchical bitmap        | 125 ns   |
| _baseline, for comparison_ | _167 ns_ |

The default tape keeps orders near the middle price and rarely empties a side, so this
barely appears in the headline numbers. `--aggressive=PCT` stresses it.

### 2. Tombstones quietly destroy an open-addressed table

A lookup scans right from the ID's starting position and stops at an empty slot, so simply
emptying a slot on delete would cut short searches for IDs further along. The first version
marked deleted slots with tombstones instead. It looked fine at 1.5M events and collapsed at
4M: tombstones never go away, so after millions of orders almost no slot is truly empty, and
lookups decay toward a full-table scan.

Backward-shift deletion (Knuth 6.4, algorithm R) closes the gap instead. It walks right from
the deleted slot until it reaches an empty one, moving each entry back into the gap unless
that would put the entry before its own starting position.

| add            | mean    | p99    |
| -------------- | ------- | ------ |
| tombstones     | 85.8 ns | 791 ns |
| backward shift | 18.6 ns | 42 ns  |

### 3. Over-provisioning capacity costs a quarter of the throughput

The arena and hash table are sized from `BookConfig::maxOrders`. Declaring room for 1M
orders when only about 5k are ever resting spreads the hash table across 24MB and the arena
across another 32MB, so every lookup risks a cache and TLB miss.

| `maxOrders` | throughput  |
| ----------- | ----------- |
| 2^20        | 22.8M ops/s |
| 2^17        | 30.2M ops/s |

Size `maxOrders` to the real live-order count, not a comfortable upper bound.

## Gaps and limitations

- **The default tape is mild.** Orders rest near a slowly moving middle price, so the
  bitmap pathology in Finding 1 barely appears in the headline.
- **The book is small.** It peaks at about 5k live orders and fits in cache, so effects
  that only appear in a much larger book are not measured.
- **No core pinning.** macOS does not offer it, so the far tail includes scheduler noise.
- **Fixed limits.** The optimized book needs its price range and maximum order count up
  front.
- **Single-threaded, one instrument.** No concurrency, routing, market data or network
  path. This is the matching core in isolation.

## Build and run

The Makefile needs nothing installed. CMake needs 3.20+.

```bash
make run-test      # unit + differential tests
make asan          # same, under ASan + UBSan
make run-bench     # the benchmark CI runs
```

```bash
cmake -B build -DCMAKE_BUILD_TYPE=Release && cmake --build build
ctest --test-dir build --output-on-failure
```

Benchmark flags: `--events=N --seed=N --reps=N --batch=N --capacity=N --tick=N
--invalid=PCT --aggressive=PCT --add=PCT --cancel=PCT --depth=TICKS`. The defaults
reproduce the results above.

### Codebase

| Path                        | What it is                                                                             |
| --------------------------- | -------------------------------------------------------------------------------------- |
| `src/types.h`               | Shared types, `Status`, `BookConfig`, and the order checks both engines call           |
| `src/orderBook.h`           | Baseline engine, templated on the allocator so the pooled variants share its code      |
| `src/poolAllocator.h`       | Freelist allocators used by the pooled baseline variants                               |
| `src/fastOrderBook.{h,cpp}` | Optimized engine: flat array, bitmaps, arena, custom hash table                        |
| `bench/flow.h`              | Deterministic order tape generator                                                     |
| `bench/histogram.h`         | Preallocated sample storage and percentile reporting                                   |
| `bench/benchmark.cpp`       | Benchmark driver, templated on the engine type                                         |
| `tests/conformance.cpp`     | Unit matching cases, plus a differential test comparing every engine after every event |
| `.github/workflows/ci.yml`  | Build, tests and sanitizers on Linux and macOS, plus the benchmark job                 |
| `src/main.cpp`              | Small demo that prints the book as it changes                                          |

Both engines expose the same concrete API with no virtual functions, and the benchmark is
templated on the engine type, so dispatch cost never enters the measurement.
