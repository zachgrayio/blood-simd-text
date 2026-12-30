# blood-simd-text

SIMD counting of short UTF-8 literals in Blood.

`simd_text.count(text, needle)` follows `str.count` semantics: left-to-right,
non-overlapping matches, zero for an empty needle. Inputs with at least 32
candidate starts and 2–4 byte needles use 32-lane byte comparisons. The mask
reduction handles matches straddling vectors and overlapping candidates.
Other cases delegate to the standard text library. There is no runtime patch,
regex engine or native dependency. SIMD performance depends on the target CPU
and compiler lowering.

## Use with stock Blood 0.0.28

In a fresh project, save this as `package.blood`:

```blood
Package {
    name: "example"
    toolchain: "0.0.28"
    deps: [
        Dep { name: "simd_text", source: .Git { url: "https://github.com/zachgrayio/blood-simd-text.git", tag: "v0.1.0" } }
    ]
}
```

Save this as `example.blood`, then run `blood pkg lock` and `blood test --frozen`:

```blood
namespace example

test "non-overlapping short literals" {
    assert simd_text.count("let x = 1; ".repeat(100), "let ") == 100
    assert simd_text.count("a".repeat(99), "aaa") == 33
}
```

## Develop

```sh
blood pkg fetch
blood check --frozen
blood lint --frozen
blood test --frozen
```

The dependency lock records package references; dependencies are not vendored.
