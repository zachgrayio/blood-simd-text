# blood-simd-text

SIMD-accelerated counting of short UTF-8 literals (2–4 bytes) for [Blood](https://github.com/anomalyco/blood) `0.0.28`.

![blood-simd-text benchmark](docs/benchmark.png)

## What this adds over upstream Blood

Upstream Blood's `std.text` provides `str.count(needle)` for general literal counting, and `std.simd` provides portable vector types (`std.simd.u8x32`), but `str.count` does not specialize dense or overlapping 2–4 byte UTF-8 needles with 32-lane vector comparisons.

`blood-simd-text` adds a pure-Blood, zero-FFI drop-in replacement (`simd_text.count`) with identical left-to-right, non-overlapping semantics:

- Uses 32-lane `std.simd.u8x32` parallel byte comparisons for 2–4 byte needles on inputs with at least 32 candidate starts.
- Fast-paths **self-disjoint needles** (where `needle[0]` does not recur in `needle[1..]`, such as `"let "` or `"fn "`) using a single `bitmask().popcount()` per 32-byte vector — zero branch loop per hit.
- Correctly resolves **overlapping needles** (such as `"aba"` or `"aaaa"`) across vector seams by clearing covered lanes via bitmask shifts and advancing the cursor past lane 31 when a match straddles the boundary.
- Delegates empty, 1-byte, >4-byte, or short inputs directly to `text.count(needle)`.

## Benchmarks

Measured on 1 MiB UTF-8 inputs (200 iterations per case, `blood build --release`, `Blood 0.0.28`, `Clang 23.1.8`, `BLOOD_CPU=native`, Intel Core i9-12900H AVX2, Linux x86_64):

| Workload (1 MiB input) | Hits / MiB | `simd_text.count` | `std str.count` | Speedup |
| --- | ---: | ---: | ---: | ---: |
| 4B overlap (`"aaaa"`) | 262,144 | **1.18 GB/s** | 0.08 GB/s | **14.3×** |
| 3B overlap (`"aba"`) | 209,714 | **1.31 GB/s** | 0.11 GB/s | **12.0×** |
| 4B dense (`"let "`) | 95,000 | **2.20 GB/s** | 0.24 GB/s | **9.1×** |
| 3B sparse (`"let"`) | 13,800 | **2.29 GB/s** | 1.67 GB/s | **1.4×** |
| 4B sparse (`"let "`) | 13,800 | **2.21 GB/s** | 1.66 GB/s | **1.3×** |
| 2B sparse (`"fn"`) | 13,800 | 2.44 GB/s | **23.6 GB/s** | 0.10×* |

*\*Note on sparse 2-byte needles: when the first byte is rare in the input, `std str.count` skips long runs without loading every lane. Use `simd_text.count` when counting 3–4 byte literals or dense/overlapping 2–4 byte tokens.*

## Quick start (Blood 0.0.28)

Save as `package.blood`:

```blood
Package {
    name: "example"
    toolchain: "0.0.28"
    deps: [
        Dep { name: "simd_text", source: .Git { url: "https://github.com/zachgrayio/blood-simd-text.git", tag: "v0.1.0" } }
    ]
}
```

Save as `example.blood`, then run `blood pkg lock` and `blood test --frozen`:

```blood
namespace example

test "count non-overlapping short UTF-8 literals" {
    assert simd_text.count("let x = 1; ".repeat(100), "let ") == 100
    assert simd_text.count("a".repeat(99), "aaa") == 33
    assert simd_text.count("ab".repeat(50), "aba") == 25
    assert simd_text.count("界".repeat(40), "界") == 40
}
```

## API overview

| Symbol | Purpose |
| --- | --- |
| `simd_text.count(text: str, needle: str) -> u64` | Count non-overlapping left-to-right occurrences of `needle` in `text` (`0` for empty `needle`). |

## Scope & limits

- Pure Blood (`caps: []`), no FFI, no runtime patch, and no regex engine.
- Actual vector lowering and throughput depend on target CPU ISA (AVX2, NEON, etc.) and compiler flags (`BLOOD_CPU=native` / `--release`).

## Development

```sh
blood pkg fetch
blood check --frozen
blood lint --frozen
blood test --frozen
```

`package.lock` records pinned package references; dependencies are not vendored.
