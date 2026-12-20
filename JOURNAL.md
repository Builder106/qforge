# JOURNAL: qforge

> random notes on decisions, pivots, bugs, and whatever else is worth remembering later.
> newest stuff at the top.

## 2026-11-07: added per-account deterministic risk reservations #feature #milestone #decision

built a bounded, single-writer Risk Limit Engine in C99 (with a C++17 API) scoped per account and instrument in the L3 book's integer tick units. gateways reserve exposure before sending an order and reconcile after fills or cancels, historical feed replay stays account-agnostic.

it reserves gross pending exposure and adverse execution losses, checks each side separately with no portfolio offsets, and supports initial/maintenance margin in basis points alongside mark-to-market equity and a kill switch, all with zero floats or hot-path allocs. overflow blocks new orders and closing orders go through the same checks, portfolio netting and liquidation are for later.

## 2026-11-06: bumped POSIX and Darwin macros so pcap_parser builds on Apple Clang #fix

Apple Clang couldn't find C99 `snprintf` in `<stdio.h>` because `src/pcap_parser.c` defined `_POSIX_C_SOURCE 199309L`. bumped it to `200809L` and added `_DARWIN_C_SOURCE` so `clock_gettime`, `nanosleep`, and `snprintf` build cleanly on both macOS and Linux.

## 2026-11-06: fixed 32-bit wraparound in the AVX2 batch matcher #fix #perf

AVX2 batch matcher in `src/simd_match.c` used `_mm_add_epi32` for prefix sums, so once maker quantities passed 4B they wrapped modulo $2^{32}$ and broke `test_simd_batch_matching_overflow` :/ added `mm_qadd_epu32` for unsigned saturating addition via vector minimums and an overflow mask, matching ARM NEON's `vqaddq_u32`.

## 2026-11-06: built a nanosecond PCAP parser and exchange feed replayer #feature #milestone #decision

wrote a zero-dependency C99/C++17 PCAP parser and packet replayer for testing exchange feeds and backtests. zero-copy decoders handle Ethernet II, nested VLANs, IPv4 + CIDR filters, UDP, TCP, NASDAQ ITCH 5.0, MoldUDP64, and QForge Native Packet Protocol (QFP), with RAII wrappers on the C++ side.

`pcap_replayer_t` can either blast packets as fast as possible (~11.5M pkt/s, 7.16 Gbps, 87ns latency) or pace them at nanosecond intervals via OS sleep and spin-waiting. end-to-end `pcap_feed_apply_to_book` hit ~3.87M orders/sec :)

## 2026-11-06: added SIMD batch matching with sub-microsecond latency #feature #milestone #decision

implemented SIMD matching paths for the L3 book targeting ARM NEON, x86 AVX2, and SSE4.2, with portable C99 fallbacks. `lob_simd_match_batch_u32` runs branchless execution via saturating prefix sums (`vqaddq_u32`), shifted budget subtraction (`vqsubq_u32`), and vector minimums (`vminq_u32`), evaluating ~988M orders/sec (~1.01ns/order) :D

Fill-Or-Kill checks also got 64-bit price crossing filters (`lob_simd_compare_prices_u64`) and parallel volume accumulation (`lob_simd_accumulate_volume_u64`).

## 2026-11-06: built a lock-free cache-aligned L3 limit order book in C/C++ #feature #milestone #decision

built a Level 3 market-by-order book in C99/C11 with a C++17 wrapper (`qforge::LimitOrderBook`), keeping `lob_order_t` and `lob_price_level_t` 64-byte aligned to avoid false sharing.

pre-allocated arenas use 64-bit tagged lock-free Treiber stacks for O(1) allocs without ABA bugs, order lookup and deletion use backward-shift open addressing, and gateway ingestion uses Dmitry Vyukov's bounded lock-free MPMC queue. benchmarks hit 6.6M+ insertions/sec (150ns), 6.5M+ cancellations/sec, and 72M+ queue ops/sec.

## 2026-07-24: added Adam and flipped matmul loops to i-k-j #feature #milestone

added the Adam optimizer (`optimizer_create_adam`) in C99 alongside SGD with momentum, and switched `tensor_matmul` from `i-j-k` to unit-stride `i-k-j` loops for better cache locality and SIMD auto-vectorization.

## 2026-05-13: GitHub rejected a Mermaid diagram that worked locally #incident

architecture diagram rendered fine in local preview then broke on GitHub because GitHub's Mermaid parser choked on syntax the local editor accepted :/ good reminder to check how GitHub actually renders it before trusting local preview.

## 2026-05-11: swapped Homebrew emscripten for standalone emsdk to drop icu4c@77 #pivot

`brew doctor` flagged a deprecated `icu4c@77`, dragged in by `emscripten -> yuicompressor -> icu4c@77`. switching toolchains to Zig, WASI SDK, or bare Clang would've meant rewriting ~240 `Module`/HEAP marshalling calls in the web demo, so i installed official emsdk in `~/emsdk`, dropped the Homebrew formula, and let `brew autoremove` clean up the rest. checked `make wasm` outputs were byte-identical first.

## 2026-05-11: Linux CI caught four portability bugs macOS Clang hid #incident

once the web demo landed, CI ran GCC with `-std=c99 -pedantic` on Ubuntu for the first time and caught four bugs macOS Clang had been hiding. `-lm` was listed before the source files so GNU ld dropped libm before seeing `exp`, `tanh`, and `log`, and under `-std=c99` glibc hides POSIX extensions like `M_PI` (in the Box-Muller sampler) and `clock_gettime` (in the benchmark).

fixed them cleanly without loosening flags: moved `-lm`, added a local `#ifndef M_PI` fallback, and used file-scoped `_POSIX_C_SOURCE` instead of throwing `-D_GNU_SOURCE` everywhere.

## 2026-05-11: caught a nasty test harness bug that made failures look like passes #incident

same CI shakeout turned up an uglier bug in `test_harness.h`, counters were declared `static` at file scope so every translation unit got its own private copy. an `ASSERT_FAIL` in `test_tensor.c` incremented that file's counter while `RUN_TEST` in `test_main.c` checked its own zeroed counter, so failing assertions could report as passes :(

GCC's `-Werror=unused-variable` finally exposed it. switched the header to `extern` declarations backed by one shared definition.

## 2026-05-11: shipped the in-browser WASM demo #milestone #decision

put together the `web/` landing page so anyone can run the C examples right in their browser with no install. Emscripten compiles each example to a ~40KB WASM module running in a Web Worker and piping stdout to xterm.js, paired with asciinema recordings on Vercel :)

## 2026-04-06: built the whole core framework in a day #milestone

built the core engine in a single day, writing tests right alongside tensors, activations, losses, dense layers, the sequential network, and SGD with momentum. wired up demos for XOR, a benchmark, a numerical gradient check, a GARCH-style synthetic market generator, and a DQN trader that beats buy-and-hold, all in ~2,000 lines of C99 with zero third-party dependencies :D
