# spv-hoard

A content-addressed cache around [`glslc`](https://github.com/google/shaderc), for build
scripts that compile many shader variants.

A build script that compiles compute shaders with `glslc` re-runs on every build of its
crate, and a shader file usually expands into dozens of variants (`-DUSE_PARAMS`,
`-DKQ8`, …). Most of those compilations produce exactly the same SPIR-V as the previous
build. `spv-hoard` keys each output on everything that determines its bytes — the
`glslc` build itself, the shared flags, the per-job defines, the shader source and every
`#include` reachable from it — and copies the cached SPIR-V when the key matches, so only
the variants that actually changed go through the compiler.

## Using it from a build script

```rust,no_run
use std::path::Path;
use spv_hoard::{Cache, Job};

fn main() {
    let out = std::env::var("OUT_DIR").expect("OUT_DIR");

    // One cache per target directory, shared by every crate that builds with it.
    let cache_dir = spv_hoard::default_cache_dir(Path::new(&out));

    // `glslc`'s --version output is part of every key, so a compiler upgrade
    // invalidates the whole cache instead of serving stale SPIR-V.
    let cache = Cache::new("glslc", cache_dir)
        .expect("glslc must be on PATH, or give the full path here")
        .flags(["-O".to_string()]);

    let jobs = [
        Job::new("shaders/gemm.comp", format!("{out}/gemm.spv")),
        Job::new("shaders/attn.comp", format!("{out}/attn_dyn.spv"))
            .define("-DUSE_PARAMS")
            .define("-DSC_MAX=256u"),
    ];

    // Compile at most 8 glslc processes at a time.
    cache.compile_all(&jobs, 8).expect("shader compilation failed");
}
```

The build script should also tell cargo what to watch, as it would without the cache:

```rust,ignore
println!("cargo:rerun-if-changed=shaders");
```

`Cache::compile_all` runs up to N `glslc` processes in parallel and fails on the first
error with the compiler's stderr. Equal keys racing each other are fine: whoever
publishes first wins and the others drop their temporary file.

## Where the cache lives

`default_cache_dir(out_dir)` resolves `OUT_DIR` (`<target>/<profile>/build/<pkg>-<hash>/out`)
to `<target>/shader-cache/v2`, so every crate in a workspace and every profile share one
cache. The `v2` in the path is the key format's version: change how keys are computed and
bump it, and old entries are ignored rather than mis-read.

Cache entries grow; nothing prunes them. `rm -rf <target>/shader-cache` is always safe.

## Layout

- `src/lib.rs` — `Job`, `Cache`, `default_cache_dir`, `Error`, and the key computation
  (FNV-1a over the tool, flags, defines, source and its transitive `#include`s).

## License

MIT, the same as the [infr](https://github.com/KessokuNet/infr) workspace this crate was
extracted from.
