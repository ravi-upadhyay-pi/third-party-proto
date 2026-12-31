# third-party-proto

Weld `proto_library` targets for unmodified upstream `.proto` files, with one target per file. The files are downloaded from pinned upstream archives; none are checked in here.

- `//protobuf` — well-known types under `google/protobuf/`.
- `//googleapis` — Google API annotations, `ByteStream`, long-running operations, and RPC status.
- `//remote_apis` — Remote Execution API v2 and its `semver` dependency.

## Setup

Add this repository, [`rules-proto`](https://github.com/ravi-upadhyay-pi/rules-proto), and [`rules-blood`](https://github.com/ravi-upadhyay-pi/rules-blood) as dependencies in your root `WELD`:

```python
git_dep(
    name = "rules_blood",
    url = "https://github.com/ravi-upadhyay-pi/rules-blood.git",
    rev = "<commit>",
)

git_dep(
    name = "rules_proto",
    url = "https://github.com/ravi-upadhyay-pi/rules-proto.git",
    rev = "<commit>",
)

git_dep(
    name = "third_party_proto",
    url = "https://github.com/ravi-upadhyay-pi/third-party-proto.git",
    rev = "<commit>",
)
```

For `rules_blood` and `rules_proto`, use the commits in this repository's `WELD`, or newer ones. Building the targets requires Clang 16 or newer.

## Usage

```starlark
load("@rules_proto//rules:defs.bzl", "proto_library")

proto_library(
    name = "cache_proto",
    srcs = ["cache.proto"],  # import "build/bazel/remote/execution/v2/remote_execution.proto";
    deps = ["@third_party_proto//remote_apis:remote_execution"],
)
```

Depend on the target for each file you import; imports of a dependency are not re-exported.

## Development

```sh
weld build //...
weld test //...
```
