# low-latency-data-structures

[![Crates.io](https://img.shields.io/crates/v/low-latency-data-structures.svg)](https://crates.io/crates/low-latency-data-structures)
[![Docs.rs](https://docs.rs/low-latency-data-structures/badge.svg)](https://docs.rs/low-latency-data-structures)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Experimental lock-free SPSC, SPMC broadcast, and SeqLock primitives tuned for
ultra-low-latency systems (HFT-style request paths, real-time telemetry,
market-data fan-out, low-jitter audio).

> **Status: experimental (`0.0.x`).** The public API may change on any release.
> Pin to an exact version if you depend on it.

## What's inside

| Module | Pattern | Send/Sync | Allocation |
| --- | --- | --- | --- |
| [`spsc`] | bounded FIFO, 1 producer, 1 consumer | `Send`, `!Sync` | up-front, optional hugepages |
| [`spmc`] | bounded broadcast, 1 producer, cloneable consumers | `Send`, `!Sync` | up-front |
| [`seqlock`] | single-writer, multi-reader cell | reader is `Send + Sync`, writer is `Send` | up-front |

SPSC and SPMC are bounded with a compile-time `CAPACITY` that must be a
power of two. None of the primitives allocate on the hot path. The SPMC and SeqLock primitives
read with seq-number validation, so the value type must implement
[`bytemuck::AnyBitPattern`].

[`spsc`]: https://docs.rs/low-latency-data-structures/latest/low_latency_data_structures/spsc/
[`spmc`]: https://docs.rs/low-latency-data-structures/latest/low_latency_data_structures/spmc/
[`seqlock`]: https://docs.rs/low-latency-data-structures/latest/low_latency_data_structures/seqlock/

## Quick start

```toml
[dependencies]
low-latency-data-structures = "=0.0.7"
```

```rust
use low_latency_data_structures::mem::global::GlobalAllocator;

// SPSC
use low_latency_data_structures::spsc;
let (mut producer, mut consumer) =
    spsc::new::<u64, 1024, GlobalAllocator>(spsc::Options::global_mlocked());
assert!(producer.push(42).is_none());
assert_eq!(consumer.pop(), Some(42));

// SPMC broadcast
use low_latency_data_structures::spmc::{self, ReadResult};
let (producer, mut c1) =
    spmc::new::<u64, 1024, GlobalAllocator>(spmc::Options::global_mlocked());
let mut c2 = c1.clone();
producer.publish(42);
assert_eq!(c1.try_read(), ReadResult::Value(42));
assert_eq!(c2.try_read(), ReadResult::Value(42));

// SeqLock
use low_latency_data_structures::seqlock;
let (writer, reader) = seqlock::new(0u64);
writer.write(42);
assert_eq!(reader.read(), 42);
```

The `Options` argument selects the backing allocator (currently
[`GlobalAllocator`] or [`HugepageAllocator`]) and per-allocator settings
like `mlock`. `Options::global_mlocked()` is a shorthand for the common
"global allocator, mlocked" case; use `Options::builder()` for anything
else.

[`GlobalAllocator`]: https://docs.rs/low-latency-data-structures/latest/low_latency_data_structures/mem/global/struct.GlobalAllocator.html
[`HugepageAllocator`]: https://docs.rs/low-latency-data-structures/latest/low_latency_data_structures/mem/hugepages/struct.HugepageAllocator.html

Three runnable hello-world examples ship in `examples/`:

```sh
cargo run --release --example spsc_hello
cargo run --release --example spmc_hello
cargo run --release --example seqlock_hello
```

## Benchmarks

Numbers below are from one laptop with the setup described below. They are
useful as an order-of-magnitude reference, not as a vendor-style "X ns" claim.
To reproduce on your hardware, run the `justfile` recipes listed under each
table.

### How to read the tables

Every benchmark was run twice on the same machine:

- **Turbo off**: the full setup below, including `no_turbo=1`. This is the
  state `just setup-cores 7,8` leaves the machine in.
- **Turbo on**: exactly the same setup, except `no_turbo=0`.

Tables with a single metric give each run its own column. Wider tables put
both runs in one cell as `turbo off / turbo on`.

> **About `no_turbo=1`.** Turning turbo off pins the cores at the 2.6 GHz
> base clock. That gives a fixed frequency and repeatable runs, but it makes
> every latency here noticeably higher than on an ordinary system with turbo
> on (`no_turbo=0`, the default on most desktops and servers). On this machine
> the turbo-off numbers are about 1.5x to 2x slower. When comparing with
> numbers measured elsewhere, use the turbo-on column. Keep in mind that turbo
> clocks on a laptop depend on temperature and power limits, so the turbo-on
> numbers move more from run to run.

> **About tails.** This laptop has SMIs (system management interrupts) that
> can't be turned off. They show up as occasional stalls of tens to hundreds
> of microseconds, invisible to the OS and unrelated to the code under test.
> Any single run is likely to catch at least one, so the max of a run measures
> when the SMI happened to land rather than the data structure. That is why
> every max is reported as `N/A*`. Lower percentiles can be hit too: treat any
> p99.9 in the tens of microseconds or more as an SMI hit, not as queue
> behaviour. Values marked `*` are affected.

### Setup

TODO: test it on hetzner dedicated

```
CPU:        Intel i7-10750H, 2.6 GHz base / 5.0 GHz max turbo,
            6 cores / 12 threads, TSC at 2.59 GHz
L1d/L1i:    32 KiB / 32 KiB per core
L2:         256 KiB per core
L3:         12 MiB shared
Kernel:     Linux 6.18.69 (NixOS 26.11)
Rust:       rustc 1.95.0
cmdline:    isolcpus=7,8 nohz_full=7,8 rcu_nocbs=7,8
            intel_idle.max_cstate=0 processor.max_cstate=0
Tuning:     scaling_governor=performance, EPP=performance on 7,8
            SMT siblings of 7 and 8 offlined (cpu 1,2)
            vm.nr_hugepages=64 (for the drain bench)
            no_turbo=1 (turbo off run) or no_turbo=0 (turbo on run)
```

The `just setup-cores 7,8` recipe applies the runtime knobs (governor,
`no_turbo=1`, sibling offline). For the turbo-on run, follow it with
`echo 0 | sudo tee /sys/devices/system/cpu/intel_pstate/no_turbo`. The
boot-time knobs (`isolcpus`, `nohz_full`, `rcu_nocbs`,
`intel_idle.max_cstate=0`) need to be in your kernel cmdline. The Criterion
micro benches were pinned to isolated core 7 with `taskset -c 7`.

### SPSC

A bounded, wait-free FIFO queue for exactly one producer thread and one
consumer thread. `push` hands the item back when the queue is full and `pop`
returns `None` when it is empty, so neither side ever blocks or allocates. The
ring buffer can optionally live on hugepages.

#### Single-thread micro (Criterion, no cross-core traffic)

One thread pushes an item and pops it straight back.

| Capacity | Turbo off | Turbo on | Off / on |
| --- | --- | --- | --- |
| 64 | 4.42 ns | 2.75 ns | 1.61x |
| 1024 | 4.30 ns | 2.66 ns | 1.62x |
| 65536 | 4.42 ns | 2.74 ns | 1.61x |

Recipe: `taskset -c 7 just bench-spsc-micro`.

#### Cross-core handoff (cores 7 + 8)

Latency from a `push` on one core to the matching `pop` on the other, with
`CAPACITY=1`.

| Percentile | Turbo off | Turbo on | Off / on |
| --- | --- | --- | --- |
| p50 | 204 ns | 120 ns | 1.70x |
| p90 | 221 ns | 128 ns | 1.73x |
| p99 | 245 ns | 134 ns | 1.83x |
| p99.9 | 264 ns | 135 ns | 1.96x |
| max | N/A* | N/A* | n/a |

> N/A* because SMI hits on my laptop make the max meaningless. See
> "About tails" above.

Recipe: `just bench-spsc-handoff 7,8`.

#### Throttled-producer offered-load sweep

User-perceived (coordinated-omission-corrected) latency for a producer firing
at a fixed rate while the consumer drains as fast as it can. `CAPACITY=4096`.

| Offered (ops/s) | p50 | p99 | p99.9 |
| --- | --- | --- | --- |
| 1 M | 221 ns / 131 ns | 287 ns / 166 ns | 322 ns / 171 ns |
| 10 M | 242 ns / 129 ns | 315 ns / 189 ns | 338 ns / 202 ns |
| 20 M | 309 ns / 151 ns | 412 ns / 213 ns | 451 ns / 13.0 us* |
| 30 M | 396 ns / 175 ns | 496 ns / 242 ns | 306 us* / 9.4 us* |
| 35 M | 147 us / 194 ns | 301 us / 253 ns | 310 us / 275 ns |
| 40 M | saturated / 206 ns | saturated / 256 ns | saturated / 281 ns |
| 50 M | saturated / 253 ns | saturated / 314 ns | saturated / 348 ns |

With turbo off, the consumer tops out at about 35.0 M ops/s. At 35 M it only
just keeps up, so a backlog builds and latency jumps to hundreds of
microseconds. From 40 M up the queue saturates (effective rate about
35.0 M ops/s). With turbo on, none of the default rates saturates, and p50
stays near 250 ns even at 50 M ops/s.

Recipe: `just bench-spsc-throttled 7,8`.

#### Cold-cache drain (regular vs hugepage)

Per-item drain cost for capacities that span L1 to beyond L3, after a 64 MiB
flush buffer evicts every cache level. Median of 7 trials per cell.

| Capacity | Bytes | Regular | Hugepage |
| --- | --- | --- | --- |
| 512 | 32 KiB | 8 ns / 6 ns | 7 ns / 8 ns |
| 8 192 | 512 KiB | 6 ns / 5 ns | 6 ns / 4 ns |
| 131 072 | 8 MiB | 7 ns / 4 ns | 6 ns / 4 ns |
| 1 048 576 | 64 MiB | 6 ns / 4 ns | 7 ns / 4 ns |

The bench reports whole nanoseconds, so a 1 ns difference is within noise. At
these sizes hugepages show no consistent win over regular pages.

Hugepages need `vm.nr_hugepages > 0`. Recipe: `just bench-spsc-drain 7,8`
after `just enable-hugepages`.

### SPMC

A bounded broadcast ring with one producer and any number of cloneable
consumers. Every consumer sees every published value. The producer never
waits for consumers: one that falls more than `CAPACITY` slots behind gets
`ReadResult::Lapped` and jumps to the newest slot. Slow readers lose data
instead of slowing the producer down.

#### Single-thread micro (Criterion, no cross-core traffic)

One thread publishes a value and reads it straight back with `try_read`.

| Capacity | Turbo off | Turbo on | Off / on |
| --- | --- | --- | --- |
| 64 | 4.55 ns | 2.84 ns | 1.60x |
| 1024 | 4.60 ns | 2.84 ns | 1.62x |
| 65536 | 4.61 ns | 2.83 ns | 1.63x |

Recipe: `taskset -c 7 just bench-spmc-micro`.

#### Cross-core handoff (cores 7 + 8)

Latency from a `publish` on one core to the matching `try_read` on the other,
with `CAPACITY=1`.

| Percentile | Turbo off | Turbo on | Off / on |
| --- | --- | --- | --- |
| p50 | 124 ns | 83 ns | 1.49x |
| p90 | 155 ns | 106 ns | 1.46x |
| p99 | 185 ns | 122 ns | 1.52x |
| p99.9 | 203 ns | 132 ns | 1.54x |
| max | N/A* | N/A* | n/a |

> N/A* because SMI hits on my laptop make the max meaningless. See
> "About tails" above.

Recipe: `just bench-spmc-handoff 7,8`.

#### Lapped recovery (`CAPACITY=128`, 2 s per delay)

The producer publishes flat out and the consumer waits a fixed delay between
reads. `Value` latency is the cost of a successful read. `Lapped` latency is
the cost of detecting and recovering from a lap. `Skipped` is how many values
a lap jumps over.

| Per-read delay | Lapped % | Value p50 | Value p99 | Lapped p50 | Skipped p50 |
| --- | --- | --- | --- | --- | --- |
| 0 ns | 1.6 % / 1.7 % | 15 ns / 9 ns | 71 ns / 50 ns | 111 ns / 67 ns | 132 / 132 |
| 38 ns | 7.2 % / 7.1 % | 15 ns / 9 ns | 93 ns / 60 ns | 119 ns / 67 ns | 133 / 133 |
| 192 ns | 14 % / 20 % | 15 ns / 33 ns | 104 ns / 67 ns | 118 ns / 74 ns | 143 / 155 |
| 771 ns | 33 % / 50 % | 57 ns / 37 ns | 101 ns / 66 ns | 116 ns / 77 ns | 184 / 185 |
| 3.9 us | 100 % / 100 % | n/a | n/a | 119 ns / 43 ns | 270 / 425 |
| 19.3 us | 100 % / 100 % | n/a | n/a | 72 ns / 84 ns | 1 295 / 2 091 |
| 77.2 us | 100 % / 100 % | n/a | n/a | 118 ns / 85 ns | 5 147 / 8 303 |

`n/a` marks rows with fewer than 100 successful reads. With turbo on the
producer publishes about 215 M values in 2 s instead of about 133 M, so at the
same consumer delay the consumer gets lapped more often and each lap skips
more values.

Recipe: `just bench-spmc-lapped 7,8`.

#### Capacity sweep (sustained producer, 2 s per capacity)

A single consumer reads as fast as it can while the producer publishes flat
out. The producer publishes about 130 M values per cell with turbo off and
about 210 M with turbo on.

| Capacity | Values read | Lapped | p50 | p99 | p99.9 |
| --- | --- | --- | --- | --- | --- |
| 16 | 18.0 M / 19.3 M | 5.85 M / 9.28 M | 55 ns / 49 ns | 116 ns / 92 ns | 132 ns / 100 ns |
| 256 | 46.2 M / 74.8 M | 336 k / 543 k | 14 ns / 9 ns | 60 ns / 37 ns | 91 ns / 54 ns |
| 4 096 | 49.4 M / 79.5 M | 19.6 k / 31.6 k | 14 ns / 9 ns | 18 ns / 11 ns | 64 ns / 44 ns |
| 65 536 | 50.9 M / 81.3 M | 1.3 k / 2.1 k | 15 ns / 9 ns | 16 ns / 10 ns | 53 ns / 32 ns |
| 1 048 576 | 50.3 M / 80.4 M | 75 / 122 | 14 ns / 9 ns | 15 ns / 10 ns | 92 ns / 73 ns |

Recipe: `just bench-spmc-capacity-sweep 7,8`.

### SeqLock

A single value shared by one writer and many readers. The writer never waits.
Readers copy the value and use a sequence number to detect a write that raced
with the copy, retrying until they get a consistent snapshot. It fits
"latest state" data, such as a top-of-book snapshot, where only the newest
value matters.

#### Single-thread micro (Criterion, no cross-core traffic)

One thread writes a value and reads it straight back.

| Benchmark | Turbo off | Turbo on | Off / on |
| --- | --- | --- | --- |
| write + read | 3.17 ns | 1.96 ns | 1.62x |

Recipe: `taskset -c 7 just bench-seqlock-micro`.

#### Cross-core handoff (cores 7 + 8)

Latency from a `write` on one core to the first `read` on the other core that
observes it.

| Percentile | Turbo off | Turbo on | Off / on |
| --- | --- | --- | --- |
| p50 | 86 ns | 55 ns | 1.56x |
| p90 | 88 ns | 56 ns | 1.57x |
| p99 | 89 ns | 64 ns | 1.39x |
| p99.9 | 98 ns | 64 ns | 1.53x |
| max | N/A* | N/A* | n/a |

> N/A* because SMI hits on my laptop make the max meaningless. See
> "About tails" above.

Recipe: `just bench-seqlock-handoff 7,8`.

## Test coverage

| Primitive | basic | loom | dhat | hugepage |
| --- | --- | --- | --- | --- |
| `spsc` | yes | yes | yes | yes |
| `spmc` | yes | no | yes | yes |
| `seqlock` | yes | no | yes | n/a |

- `basic` exercises behaviour through the public API on real `std::thread`
  threads.
- `loom` runs the SPSC model under [loom](https://crates.io/crates/loom),
  including should-panic cases that confirm loom catches a second producer
  and a second consumer.
- `dhat` asserts zero hot-path heap allocations via [dhat](https://crates.io/crates/dhat).
- `hugepage` exercises the optional `mmap(MAP_HUGETLB)` allocator. Needs
  `vm.nr_hugepages > 0` on the host.

Run with `just test-basic`, `just test-loom`, `just test-dhat`,
`just test-e2e-smoke`, or `just test-all`.

## MSRV and features

- Rust 1.95 (2024 edition).
- Default features: none.
- Internal-only features (used by the test suite and by the CI examples; not
  intended for downstream use):
  - `tests_basic`, `tests_loom`, `tests_dhat`, `tests_hugepage`: enable the
    corresponding test groups.
  - `_bench_utils`: gates an internal `bench` helper module used by the
    bundled benchmark examples.

## Other production-ready crates in this space

If you need a battle-tested, stable-API alternative today, take a look at:

- [`crossbeam-queue`](https://crates.io/crates/crossbeam-queue) for general
  MPMC and SPSC bounded queues.
- [`ringbuf`](https://crates.io/crates/ringbuf) for a mature SPSC ring with
  blocking and split APIs.
- [`kanal`](https://crates.io/crates/kanal) for cross-thread async/sync
  channels.
- [`rtrb`](https://crates.io/crates/rtrb) for a real-time-focused SPSC ring.

This crate is not trying to replace those. It is a focused 0.0.x experiment
in squeezing the last hundred-or-so nanoseconds out of a few specific
patterns with deliberate platform assumptions (x86_64, isolated cores,
hugepages where relevant).

## License

MIT. See [`LICENSE`](LICENSE).
