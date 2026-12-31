load("@rules_proto//rules:defs.bzl", "proto_library")

http_archive(
    name = "archive",
    sha256 = "c3a0a9ece8932e31c3b736e2db18b1c42e7070cd9b881388b26d01aa71e24ca2",
    size_bytes = 9602477,
    strip_prefix = "protobuf-31.1",
    sub_targets = [
        "src/google/protobuf/any.proto",
        "src/google/protobuf/descriptor.proto",
        "src/google/protobuf/duration.proto",
        "src/google/protobuf/empty.proto",
        "src/google/protobuf/timestamp.proto",
        "src/google/protobuf/wrappers.proto",
    ],
    urls = ["https://github.com/protocolbuffers/protobuf/archive/refs/tags/v31.1.tar.gz"],
)

proto_library(
    name = "any",
    srcs = {"google/protobuf/any.proto": ":archive[src/google/protobuf/any.proto]"},
    visibility = ["PUBLIC"],
)

proto_library(
    name = "descriptor",
    srcs = {"google/protobuf/descriptor.proto": ":archive[src/google/protobuf/descriptor.proto]"},
    visibility = ["PUBLIC"],
)

proto_library(
    name = "duration",
    srcs = {"google/protobuf/duration.proto": ":archive[src/google/protobuf/duration.proto]"},
    visibility = ["PUBLIC"],
)

proto_library(
    name = "empty",
    srcs = {"google/protobuf/empty.proto": ":archive[src/google/protobuf/empty.proto]"},
    visibility = ["PUBLIC"],
)

proto_library(
    name = "timestamp",
    srcs = {"google/protobuf/timestamp.proto": ":archive[src/google/protobuf/timestamp.proto]"},
    visibility = ["PUBLIC"],
)

proto_library(
    name = "wrappers",
    srcs = {"google/protobuf/wrappers.proto": ":archive[src/google/protobuf/wrappers.proto]"},
    visibility = ["PUBLIC"],
)
