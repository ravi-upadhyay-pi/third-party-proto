# third-party-proto

Buck2 `proto_library` targets for unmodified upstream `.proto` files, with one target per file. The files are downloaded from pinned upstream archives; none are checked in here.

- `//protobuf` — well-known types under `google/protobuf/`.
- `//googleapis` — Google API annotations, `ByteStream`, long-running operations, and RPC status.
- `//remote_apis` — Remote Execution API v2 and its `semver` dependency.

## Setup

Add this repository, [`rules-proto`](https://github.com/ravi-upadhyay-pi/rules-proto), and [`rules-blood`](https://github.com/ravi-upadhyay-pi/rules-blood) as external cells in your root `.buckconfig`:

```ini
[cells]
rules_blood = rules_blood
rules_proto = rules_proto
third_party_proto = third_party_proto

[external_cells]
rules_blood = git
rules_proto = git
third_party_proto = git

[external_cell_rules_blood]
git_origin = https://github.com/ravi-upadhyay-pi/rules-blood.git
commit_hash = <commit>

[external_cell_rules_proto]
git_origin = https://github.com/ravi-upadhyay-pi/rules-proto.git
commit_hash = <commit>

[external_cell_third_party_proto]
git_origin = https://github.com/ravi-upadhyay-pi/third-party-proto.git
commit_hash = <commit>
```

For `rules_blood` and `rules_proto`, use the commits in this repository's `.buckconfig`, or newer ones. Building the targets requires Clang 16 or newer.

## Usage

```starlark
load("@rules_proto//buck2:defs.bzl", "proto_library")

proto_library(
    name = "cache_proto",
    srcs = ["cache.proto"],  # import "build/bazel/remote/execution/v2/remote_execution.proto";
    deps = ["@third_party_proto//remote_apis:remote_execution"],
)
```

Depend on the target for each file you import; imports of a dependency are not re-exported.

## Development

```sh
buck2 build //...
buck2 test //...
```
