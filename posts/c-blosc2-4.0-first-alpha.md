<!--
.. title: C-Blosc2 4.0.0-alpha1: How the Next Generation Is Shaping Up
.. slug: c-blosc2-4.0-first-alpha
.. date: 2026-12-31 09:30:00 UTC
.. tags: C-Blosc2, Blosc2, Sovereign-Tech-Agency, release, alpha, MiniExpr, stores, encryption
.. category: posts
.. link:
.. description: A casual progress digest of what has already landed on the C-Blosc2 4.0 next branch, mapped against our Sovereign Tech Agency roadmap.
.. type: text
.. author: Héctor Martínez, J. David Ibáñez, Francesc Alted
-->

About six weeks ago we shared the news of our [Sovereign Tech Agency (STA) award](/posts/sta-award-blosc2/), kicking off a 15-month effort to modernize and harden **C-Blosc2**. On November 24 we cut the `next` branch to build C-Blosc2 4.0 in the open — and as we wrap up the year and tag **`4.0.0.alpha1`**, here is a quick, readable snapshot of how it is shaping up.

It is still an **early preview**: APIs and on-disk formats can evolve before 4.0 goes final, so this is the ideal time to try things out and send feedback.

<!-- TEASER_END -->

---

## STA Roadmap at a Glance

| STA Pillar | Already in `4.0.0.alpha1` | Up Next |
| --- | --- | --- |
| **1. Open Standards & Native C Containers** | Native `EmbedStore`, `DictStore`, and `TreeStore`, plus consolidated format specs | Native C `CTable`, community RFC reviews & Steering Council sign-off |
| **2. Intelligent Slicing & Fast Data Skipping** | Core C readers, predicate filtering, min–max summaries, indexing, and sorting | High-level multidimensional slicing in `b2nd`, `CTable` pruning & user docs |
| **3. Computing on Compressed Data** | Opt-in B2ND compute engine powered by MiniExpr `1.0.0.beta1` (native & WASM32) | Remaining compute migrations, `CTable` integration & API stabilization |
| **4. Encryption & Hardened Security** | Wrapped-chunk format (incl. variable-length blocks), fuzzing & Zstd `1.6.0` | ChaCha20-Poly1305 cipher, `SECURITY.md`, broader OSS-Fuzz & static analysis |
| **Cross-Cutting** | Blizz `1.0.0beta1`, optional secondary compression, `s390x`/WASM32/Cygwin CI | Full docs overhaul, tutorials & downstream integration suites |

---

## 1. Open Data Standards & Native C Containers

One core goal of our STA project is freeing Blosc2's containers from Python so C/C++, Rust, Julia, Go, and WebAssembly apps can use them directly. Three native C stores have now landed in [`include/stores.h`](https://codeberg.org/Blosc/c-blosc2/src/branch/next/include/stores.h), alongside consolidated format docs under [`specs/`](https://codeberg.org/Blosc/c-blosc2/src/branch/next/specs):

- **`EmbedStore`** packs multiple super-chunks into a single compact arena with a MessagePack index (upgrading Python V1 stores to V2 on flush).
- **`DictStore`** is a flat key-value store backed by an inner `EmbedStore` that lives in memory, a `.b2d` directory, or an atomic `.b2z` archive. Keys are opaque names — no key-derived subdirectories are created — with threshold-based embedding and lazy metadata.
- **`TreeStore`** adds a real hierarchical store over `/` paths using a path trie, complete with subtree views, recursive walkers, and per-group metadata compatible with Python-Blosc2.

Here is how simple creating and populating a hierarchical `.b2z` archive already looks in C:

```c
#include "stores.h"

blosc2_tree_store *ts = NULL;
blosc2_tree_store_new(&ts, (const uint8_t *)"experiment.b2z", NULL, 1024);

blosc2_store_value val = {.tag = BLOSC2_STORE_VALUE_SCHUNK, .schunk = temp_sc};
blosc2_tree_store_set(ts, (const uint8_t *)"/run1/temperature", &val);

blosc2_tree_store_close(ts);
blosc2_tree_store_free(ts);
```

**Up next:** Native C **`CTable`**, followed by community RFC reviews and Blosc Steering Council endorsement.

---

## 2. Intelligent Slicing & Fast Data Skipping

The core C building blocks for fast, memory-bounded data access have also landed in [`blosc/b2nd-index.c`](https://codeberg.org/Blosc/c-blosc2/src/branch/next/blosc/b2nd-index.c) (part of [PR #38](https://codeberg.org/Blosc/c-blosc2/pulls/38)): bounded-memory readers for strided slices and structured fields, predicate-based row filtering that skips irrelevant segments, multi-level min–max chunk summaries for zone-map pruning, sorted-run and bucketed index lookups, and bounded-memory multi-key sorting.

**Up next:** Ergonomic high-level multidimensional slicing in `b2nd`, wiring these pruning primitives into C `CTable`, and adding user-facing reference docs and C examples.

---

## 3. Computing Directly on Compressed Data

Our biggest drop so far is [PR #38](https://codeberg.org/Blosc/c-blosc2/pulls/38), which brings an opt-in native C compute engine (`-DBLOSC2_BUILD_COMPUTE=ON`) powered by **MiniExpr `1.0.0.beta1`** directly into C-Blosc2 — with **zero Python or NumPy runtime required**. Standalone builds stay lightweight and compression-only by default.

Here is an excerpt from [`examples/b2nd/example_exec_eval.c`](https://codeberg.org/Blosc/c-blosc2/src/branch/next/examples/b2nd/example_exec_eval.c) evaluating an expression straight over compressed arrays:

```c
#include "b2nd_exec.h"

const char *names[2] = {"x", "y"};
const b2nd_array_t *inputs[2] = {x, y};
b2nd_exec_error_t err = B2ND_EXEC_ERROR_INITIALIZER;

b2nd_exec_status_t st = b2nd_eval("sin(x) * 2.5 + y", names, inputs, 2,
                                  NULL, &out, &err);
```

Under the same opt-in build ([`include/b2nd_exec.h`](https://codeberg.org/Blosc/c-blosc2/src/branch/next/include/b2nd_exec.h), [`include/b2nd_matmul.h`](https://codeberg.org/Blosc/c-blosc2/src/branch/next/include/b2nd_matmul.h)), C-Blosc2 can already run staged execution plans, reductions and cumulative scans, numerical array constructors, grouped aggregations, UTF-8 text operations, random sampling, and matrix products / tensor contractions (with optional BLAS acceleration, native BF16 support, and an early macOS Metal prototype). Better yet, our CI already builds and tests the compute core on **WebAssembly (Emscripten WASM32)**.

---

## 4. Built-in Data Encryption & Hardened Security

The encryption plumbing is now in place on `next`: chunk format v7 and frame format v4 support **wrapped chunks** where an outer codec encrypts and authenticates each block, and [PR #36](https://codeberg.org/Blosc/c-blosc2/pulls/36) extended this to **variable-length blocks** (keeping per-block uncompressed sizes in cleartext while authenticating them as associated data). A new fuzz harness tests wrapping and expansion edge cases, and `next` carries forward the 3.9–3.10 hardening fixes, including Zstd `1.6.0`.

Right behind `4.0.0.alpha1`, our first concrete cipher — **ChaCha20-Poly1305** — is actively being finalized in [PR #40](https://codeberg.org/Blosc/c-blosc2/pulls/40), followed by `SECURITY.md`, broader OSS-Fuzz coverage, and CI static analysis.

---

## Bonus: Blizz & Wider Portability

Carried over from the 3.10 line, **Blizz `1.0.0beta1`** is our new built-in adaptive codec with no Zstd dependency (and lossless BF16 weight packing that the new BF16 matrix routines can consume directly). A couple of quick level-8 snapshots from [`bench/results-blizz/platforms.md`](https://codeberg.org/Blosc/c-blosc2/src/branch/next/bench/results-blizz/platforms.md):

- **Miranda** (302 MB FP64 scientific data): **2.37×** ratio at **21.2 GB/s encode / 39.2 GB/s decode** on an Apple M4 Pro (12 threads), and **27.8 / 31.3 GB/s** on a Core i9-13900K (32 threads).
- **Qwen2.5-7B** (BF16 weights): **1.45×** lossless ratio at **9.2 / 18.5 GB/s** on M4 Pro (**14.8 / 20.3 GB/s** on i9-13900K).

Rounding things out, `next` also adds optional chunk-wide secondary compression and expanded CI covering Linux `s390x` big-endian, Emscripten WASM32, and Cygwin.

---

## Try It Out & Help Shape 4.0

Grab `next` from [Codeberg](https://codeberg.org/Blosc/c-blosc2/src/branch/next) or [GitHub](https://github.com/Blosc/c-blosc2/tree/next) and build it with compute enabled (CMake fetches the pinned MiniExpr `1.0.0.beta1` automatically):

```sh
git clone -b next https://codeberg.org/Blosc/c-blosc2.git
cmake -S c-blosc2 -B build -DCMAKE_BUILD_TYPE=Release -DBLOSC2_BUILD_COMPUTE=ON
cmake --build build --parallel
ctest --test-dir build --output-on-failure
```

This is an **alpha preview** — great for kicking the tires and sending feedback, not yet for production archives. Thanks again to the [Sovereign Tech Agency](https://www.sovereign.tech/) and every contributor helping bring C-Blosc2 4.0 to life!

Happy new year and enjoy data!

The Blosc Development Team\
**Compress Better, Compute Bigger, Share Safer**
