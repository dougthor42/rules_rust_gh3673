# rules_rust_qh3673

This is a minimum (well, hopefully minimum) reproduction of
https://github.com/bazelbuild/rules_rust/issues/3673.

When `./rust/rupyle/BUILD.bazel` uses `rust_shared_library`, the Bazel build
**succeeds** (well, with warnings):

```console
$ bazel clean --expunge_async
$ bazel build //...
Starting local Bazel server (8.3.1) and connecting to it...
INFO: Analyzed target //rust/rupyle:rupyle (182 packages loaded, 4849 targets configured).
INFO: From Compiling Rust cdylib rupyle (1 files):
warning: unused variable: `m`
 --> rust/rupyle/src/lib.rs:4:11
  |
4 | fn rupyle(m: &Bound<'_, PyModule>) -> PyResult<()> {
  |           ^ help: if this is intentional, prefix it with an underscore: `_m`
  |
  = note: `#[warn(unused_variables)]` on by default

warning: function `rupyle` is never used
 --> rust/rupyle/src/lib.rs:4:4
  |
4 | fn rupyle(m: &Bound<'_, PyModule>) -> PyResult<()> {
  |    ^^^^^^
  |
  = note: `#[warn(dead_code)]` on by default

warning: 2 warnings emitted

INFO: Found 1 target...
Target //rust/rupyle:rupyle up-to-date:
  bazel-bin/rust/rupyle/librupyle.so
INFO: Elapsed time: 95.916s, Critical Path: 66.16s
INFO: 339 processes: 188 internal, 151 linux-sandbox.
INFO: Build completed successfully, 339 total actions
```

When `./rust/rupyle/BUILD.bazel` uses `pyo3_extension`, the Bazel build **fails**:


```console
$ bazel clean --expunge_async
$ bazel build //...
Starting local Bazel server (8.3.1) and connecting to it...
INFO: Analyzed target //rust/rupyle:rupyle (220 packages loaded, 8865 targets configured).
ERROR: /usr/local/google/home/dthor/dev/rules_rust_gh3673/rust/rupyle/BUILD.bazel:8:15: Compiling Rust cdylib rupyle_shared (1 files) failed: (Exit 1): process_wrapper failed: error executing Rustc command (from target //rust/rupyle:rupyle_shared) bazel-out/k8-opt-exec-ST-d57f47055a04/bin/external/rules_rust+/util/process_wrapper/process_wrapper --arg-file ... (remaining 78 arguments skipped)

Use --sandbox_debug to see verbose messages from the sandbox and retain the sandbox build root for debugging
error[E0464]: multiple candidates for `rlib` dependency `pyo3` found
 --> rust/rupyle/src/lib.rs:1:5
  |
1 | use pyo3::prelude::*;
  |     ^^^^
  |
  = note: candidate #1: /usr/local/google/home/dthor/.cache/bazel/_bazel_dthor/4694a8953092b95debe3597f43698eea/execroot/_main/bazel-out/k8-opt/bin/external/rules_rust++crate+crates__pyo3-0.25.1/libpyo3-1355962980.rlib
  = note: candidate #2: /usr/local/google/home/dthor/.cache/bazel/_bazel_dthor/4694a8953092b95debe3597f43698eea/execroot/_main/bazel-out/k8-opt/bin/external/rules_rust_pyo3++rust_ext+rpyo3c__pyo3-0.26.0/libpyo3-1261929454.rlib

error[E0412]: cannot find type `Bound` in this scope
 --> rust/rupyle/src/lib.rs:4:15
  |
4 | fn rupyle(m: &Bound<'_, PyModule>) -> PyResult<()> {
  |               ^^^^^ not found in this scope
  |
help: consider importing this enum
  |
1 + use std::range::Bound;
  |

error[E0412]: cannot find type `PyModule` in this scope
 --> rust/rupyle/src/lib.rs:4:25
  |
4 | fn rupyle(m: &Bound<'_, PyModule>) -> PyResult<()> {
  |                         ^^^^^^^^ not found in this scope
  |
help: you might be missing a type parameter
  |
4 | fn rupyle<PyModule>(m: &Bound<'_, PyModule>) -> PyResult<()> {
  |          ++++++++++

error[E0412]: cannot find type `PyResult` in this scope
 --> rust/rupyle/src/lib.rs:4:39
  |
4 | fn rupyle(m: &Bound<'_, PyModule>) -> PyResult<()> {
  |                                       ^^^^^^^^ help: an enum with a similar name exists: `Result`
 --> /rustc/6b00bc3880198600130e1cf62b8f8a93494488cc/library/core/src/result.rs:548:1
  |
  = note: similarly named enum `Result` defined here

error: aborting due to 4 previous errors

Some errors have detailed explanations: E0412, E0464.
For more information about an error, try `rustc --explain E0412`.
Target //rust/rupyle:rupyle failed to build
Use --verbose_failures to see the command lines of failed build steps.
INFO: Elapsed time: 114.279s, Critical Path: 72.33s
INFO: 491 processes: 248 internal, 243 linux-sandbox.
ERROR: Build did NOT complete successfully
```
