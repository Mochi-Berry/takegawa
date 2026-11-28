# takegawa (mochi_modules) — source layer marker

takegawa — small C utility library with compatibility shims and examples

This repository is an **upstream source tree**, not an installable shim
module, so this directory contains no prebuilt binary and no plugin entry
point. It records the native build instead:

```text
mochi_modules/
├── manifest.json   build command + artifact map (no fake binary)
└── README.md       this note
```

## Build

```bash
make
```

Produces:

* libtakegawa.* (static/shared library)
* examples/* (sample binaries)

## Consumers

utility layer used by the engine-side compatibility code

## Note

This repository is a C library source tree. It ships no prebuilt binary and no JavaScript package; the two layer directories exist so every repo in the org has the same shape and the loader can resolve them uniformly.
