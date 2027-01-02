load("@rules_proto//rules:defs.weld", proto)

http_archive(
    name: "archive",
    sha256: "c3a0a9ece8932e31c3b736e2db18b1c42e7070cd9b881388b26d01aa71e24ca2",
    size_bytes: 9602477,
    strip_prefix: "protobuf-31.1",
    sub_targets: {
        any: "src/google/protobuf/any.proto",
        descriptor: "src/google/protobuf/descriptor.proto",
        duration: "src/google/protobuf/duration.proto",
        empty: "src/google/protobuf/empty.proto",
        timestamp: "src/google/protobuf/timestamp.proto",
        wrappers: "src/google/protobuf/wrappers.proto",
    },
    urls: ["https://github.com/protocolbuffers/protobuf/archive/refs/tags/v31.1.tar.gz"],
)

proto.proto_library(
    name: "any",
    named_srcs: { "google/protobuf/any.proto": ":archive[any]" },
    visibility: ["PUBLIC"],
)

proto.proto_library(
    name: "descriptor",
    named_srcs: { "google/protobuf/descriptor.proto": ":archive[descriptor]" },
    visibility: ["PUBLIC"],
)

proto.proto_library(
    name: "duration",
    named_srcs: { "google/protobuf/duration.proto": ":archive[duration]" },
    visibility: ["PUBLIC"],
)

proto.proto_library(
    name: "empty",
    named_srcs: { "google/protobuf/empty.proto": ":archive[empty]" },
    visibility: ["PUBLIC"],
)

proto.proto_library(
    name: "timestamp",
    named_srcs: { "google/protobuf/timestamp.proto": ":archive[timestamp]" },
    visibility: ["PUBLIC"],
)

proto.proto_library(
    name: "wrappers",
    named_srcs: { "google/protobuf/wrappers.proto": ":archive[wrappers]" },
    visibility: ["PUBLIC"],
)
