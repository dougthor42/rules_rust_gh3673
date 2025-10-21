To generate:

```
$ bazel aquery //rust/rupyle:rupyle > aquery_results/actions_with_rust_shared_lib.txt
$ # edit rust/rupyle/src/BUILD.bazel
$ bazel aquery //rust/rupyle:rupyle_shared > aquery_results/actions_with_pyo3_extension.txt
```
