---
name: "tigerstyle"
description: "Write, design, or review any code (services, libraries, CLIs, internal tools, scripts) in TigerStyle: safety, then performance, then experience; explicit limits, assertions, zero deps."
---

# TigerStyle

TigerStyle is TigerBeetle's engineering methodology (tigerstyle.dev, full guide: github.com/tigerbeetle/tigerbeetle/blob/main/docs/TIGER_STYLE.md). It builds on NASA's Power of Ten rules. This skill applies it to *all* code: backend, product, internal tooling, scripts. Frontend specifics are in `tigerstyle-frontend`. Simulation testing is in `tigerstyle-dst`.

The premise: zero legacy. Every piece of software is written from first principles, logically, and so that it can be deterministically simulation tested (DST).

## Priorities (in order)

1. **Safety**: the program checks itself while it runs and crashes on a violated expectation.
2. **Performance**: designed in from the start with napkin math.
3. **Experience**: lowest total cost of ownership for whoever reads and runs the code.

When two of these conflict, the higher one wins. Say which tradeoff you made and why.

## Workflow

### 1. Design before code (go slow to go fast)

For anything bigger than a small fix, write a short design note before writing code. Put it in the PR description, a `docs/design/` file, or at the top of the module:

- **Problem**: what the code does, in domain nouns and verbs.
- **Limits table**: every resource with a fixed upper bound. Include max requests in flight, queue depth, message size, batch size, retries, timeouts, connections, memory budget and file size. Every row has a number and a unit.
- **Fault model**: which interfaces can fail and how. For the network: drop, delay, duplicate, reorder, partition. For storage: latency, torn write, corruption, full disk. Also clock skew, process crash, and bad input. State what the code survives and what makes it crash.
- **Napkin math**: estimate the four resources (network, storage, memory, compute), each for bandwidth and latency. Optimize the slowest first, in the order network, then storage, then memory, then CPU, weighted by how often each is used. Aim to be roughly right.
- **Interfaces**: the logical interface in front of each non-deterministic physical one (clock, network, disk, randomness, OS). Keep the surface area small.
- **Control plane vs data plane**: what is batched, where the assertions live, and what the hot loop is.

Simplicity is the last revision of a design, not the first draft. If the design looks complicated, iterate on it before coding.

### 2. Write code under the rules below

### 3. Make it simulatable

All non-determinism goes behind injected interfaces, so the `tigerstyle-dst` skill can drive the code. If something can't be simulated, the design isn't finished.

### 4. Review with the checklist at the end

## Safety rules

**Control flow**
- Keep control flow simple and explicit. **No recursion.** Use an explicit, bounded stack instead.
- Use few abstractions, and only ones that match the domain. Every abstraction can leak.
- Centralize control flow: **push `if`s up** into the parent and **push `for`s down** into helpers.
- Keep leaf functions pure: they compute a change and return it, and the parent applies it and owns the state.
- Don't react directly to external events. Queue them and process them in batches on your own schedule (a tick or fixed interval).
- Functions run to completion. Don't suspend in the middle of an invariant, because preconditions have to hold for the whole call.

**Limits**
- **Put a limit on everything.** Every loop, queue, buffer, retry, recursion substitute and connection pool has a fixed maximum, and that maximum is asserted.
- Loops that are meant to run forever, such as an event loop, get an assertion saying so.
- Use explicitly sized types (`u32`, `i64`, `uint32`). Avoid architecture-dependent sizes (`usize`, `int`, `size_t`) in data and protocol code.
- **70 lines per function, hard limit.** Lines are at most 100 columns.

**Memory**
- Allocate all memory at startup. Don't allocate, free or grow after initialization. In GC languages: preallocate, use fixed-capacity pools and ring buffers, and assert that capacity is never exceeded. Never let a collection grow without bound.
- Declare variables in the smallest possible scope and keep few variables live. Declare each one next to where it's used, to shrink the gap between where a value is checked and where it's used.
- Don't duplicate state or alias variables.

**Assertions**
- An assertion failure is a programmer error, so **crash**. Keep assertions on in production.
- Average **at least 2 assertions per function**. Assert arguments, return values, preconditions, postconditions and invariants. Never operate on unchecked data.
- **Pair assertions**: check each property on at least two code paths, for example before a write and after the matching read.
- **Positive and negative space**: assert what must be true *and* what must not be. Bugs live at the boundary between valid and invalid.
- Split compound assertions: `assert(a); assert(b);`, not `assert(a and b)`.
- Write implications as `if (a) assert(b);`.
- Assert relationships between compile-time constants, such as `assert(batch_max * message_size_max <= buffer_size)`.
- Use a blatantly true assertion as documentation when a condition is both critical and surprising.
- Assertions record your mental model of the code. They don't replace having one.

**Conditionals and errors**
- Split compound conditions into nested `if/else`. Turn `else if` chains into `else { if … }` trees.
- For each `if`, decide whether it needs an `else` so that both spaces are handled or asserted.
- State invariants positively: `if (index < count)`, not `if (!(index >= count))`.
- **Handle every error.** Mishandled non-fatal errors cause most catastrophic failures, so test error paths explicitly.
- Distinguish **operating errors** (expected, such as a timeout or bad input, which you handle) from **programmer errors** (violated invariants, which crash).

**Interfaces**
- The quality of an interface dominates safety, performance and experience. Minimize its surface area.
- Wrap every non-deterministic physical interface (time, network, disk, randomness, threads, environment variables) in a deterministic logical one, and inject it.
- Put control flow at the top and data flow at the bottom.
- **Dimensionality**: simplify signatures, because every branch at a call site multiplies through the call graph. Return types from simplest to most complex: `void`, then `bool`, then `u64`, then `?u64`, then `!u64`. Use the simplest that works.
- Use an options struct when arguments of the same type could be swapped. Name nullable parameters so `null` is clear at the call site. Pass options explicitly instead of relying on library defaults.

**Off-by-one**
- `index`, `count` and `size` are different kinds of value. Index + 1 = count. Count × unit = size. Use distinct types or branded types where the language allows.
- Make the intent of every division explicit: exact, floor or ceiling.

**Zero technical debt**: do it right the first time. Fix problems when you find them, not later.

**Zero dependencies**: each dependency adds safety, performance, supply-chain and install-time cost. Use the toolchain and standard library. Every exception needs a written justification in `DEPENDENCIES.md`.

Turn on every compiler warning at the strictest setting from day one, and make warnings errors.

## Performance rules

- Do the napkin math during design. That is when the 1000× wins are available.
- **Separate the control plane from the data plane** through batching. With big batches, assertions and bookkeeping in the control plane cost almost nothing.
- **Bigger roads**: use larger blocks and batches to amortize fixed costs, and use concurrency where it adds throughput.
- **Zero copy, zero deserialization**: in the data plane, work on data in place. Use fixed-size, cache-line-aligned structs with fields ordered largest first. Zero all padding: no buffer bleeds, which leak data and break determinism.
- Give the CPU large, predictable chunks of work. Pull hot loops into standalone functions with primitive arguments and no `self`.
- Pass arguments larger than 16 bytes by const reference when they shouldn't be copied. Construct large structs in place through out-pointers.

## Experience rules

**Naming**
- Get the nouns and verbs right, using the domain's words.
- Use `snake_case` wherever the language and project allow it. Don't abbreviate, except for loop indices in tight math code. Capitalize acronyms consistently (`VSRState`).
- **Big-endian naming with units and qualifiers last**: `latency_ms_max`, `connection_delay_ms_max`, `request_timeout_ms`. Not `max_latency`.
- Give related names equal length so they line up: `source`/`target`, not `src`/`dest`.
- Prefix helpers with their caller's name: `read_sector()`, `read_sector_callback()`. Callbacks go last in parameter lists.
- Prefer nouns over adjectives (`config.pipeline_max`). Avoid names that mean different things in different subsystems.
- Pass singletons such as allocators, tracers, clocks and PRNGs through constructors, positionally, from most general to most specific.
- In scripts, use long flags (`--force`). Short flags are for interactive use.

**Organization**
- Order the file for the reader: `main` and the important items first. In a struct: fields, then types, then methods. Sort alphabetically when no other order is obviously right.
- Promote complex nested types to the top level.
- Comments are full sentences: capital letter, full stop, a space after `//`. Explain **why** and how. Each test file opens with its goal and method.
- Put blank lines around a resource acquisition and its matching release, so leaks stand out.
- Commit messages are descriptive, because they live on in `git blame`.

**Formatting**: use the language's canonical formatter, 4-space indent, a 100-column hard limit, and trailing commas so wrapped lists stay readable. Use braces on `if` unless it fits on one line.

## Applying it by domain

**Services and product backends**
- Size every queue, then apply backpressure or reject at admission when it's full. Never let a queue grow without limit.
- Run on fixed ticks (timeouts, heartbeats and flushes are counted in ticks), not timer-per-request chaos.
- Batch requests in the data plane. Every network call has a timeout, and retries have a limit.
- Validate external input at the edge into typed, asserted structs. Interior code never sees unchecked data.

**Internal tooling and scripts**
- Write scripts in the project's main language, not shell, for portability and type safety (TigerBeetle uses `scripts/*.zig`).
- Use long flags, explicit options, and output that is the same on every run (sorted, stable formatting, no timestamps unless asked for).
- Bound retries, parallelism and output size. Assert preconditions (correct repo, clean tree, versions) before acting. Use `--dry-run` for anything destructive.
- Standardize on one toolchain so tooling complexity doesn't grow with the team.

**Existing non-TigerStyle code**: don't rewrite it unless asked. New code follows the rules. Code you touch gets assertions and limits at its boundary, and remaining debt is noted explicitly.

## Language translations

| Concept | Zig | Rust | Go | TypeScript | Python |
|---|---|---|---|---|---|
| Assert, on in prod | `std.debug.assert` (keep ReleaseSafe) | `assert!` (not `debug_assert!`) | `if !cond { panic(...) }` helper | `function assert(c: unknown): asserts c` that throws | explicit `if not c: raise AssertionError` (plain `assert` is stripped by `-O`) |
| Sized ints | `u32` | `u32` | `uint32` | branded `number` with range asserts, or `bigint` for u64 | assert ranges explicitly |
| Static allocation | allocate in `init`, no allocator after | `Vec::with_capacity` + assert `len < cap` | preallocated slices with fixed cap | preallocated arrays and ring buffers | preallocated lists and `array`/`numpy` buffers |
| Bounded concurrency | fixed IO depth | fixed worker pool and bounded channel | fixed worker pool, buffered channel with assert | semaphore with max | bounded `asyncio.Queue(maxsize)` |
| Deterministic iteration | ordered containers | `BTreeMap` or fixed hasher | sort map keys | `Map` (insertion order) | sort keys; set `PYTHONHASHSEED` |

## Review checklist

- [ ] A design note exists, with a limits table, fault model and napkin math.
- [ ] Every loop, queue, buffer, retry and timeout has a numeric limit, and the limit is asserted.
- [ ] No recursion. No function longer than 70 lines. No line longer than 100 columns.
- [ ] At least 2 assertions per function on average, with pairs, positive and negative space, and split compound asserts.
- [ ] No allocation or unbounded growth after init in hot paths.
- [ ] All non-determinism (time, random, network, disk, threads, env) is behind injected interfaces.
- [ ] Every error is handled. Operating errors are separated from programmer errors. Error paths are tested.
- [ ] Index, count and size are distinct. Division intent is explicit.
- [ ] Names are big-endian, have units last, and aren't abbreviated. Related names line up. Callbacks are last.
- [ ] No new dependency, or a written justification for it.
- [ ] Comments explain why. Commit messages are descriptive.
- [ ] The code is ready for DST (see `tigerstyle-dst`).

When reviewing, report violations grouped by Safety, then Performance, then Experience. Quote the rule, show the fix, and say what's left over.