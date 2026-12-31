load("@rules_proto//rules:defs.bzl", "proto_library")

http_archive(
    name = "archive",
    sha256 = "cb13c72ea0fe0644b3c76a805d241c40ca662cb3ce8a5ca9fc0e0d929d6c6f2b",
    size_bytes = 13928914,
    strip_prefix = "googleapis-c103646a1383cfaedcf3c4c8aa6a33f6c5b27bf5",
    sub_targets = [
        "google/api/annotations.proto",
        "google/api/client.proto",
        "google/api/field_behavior.proto",
        "google/api/http.proto",
        "google/api/launch_stage.proto",
        "google/bytestream/bytestream.proto",
        "google/longrunning/operations.proto",
        "google/rpc/status.proto",
    ],
    urls = ["https://github.com/googleapis/googleapis/archive/c103646a1383cfaedcf3c4c8aa6a33f6c5b27bf5.tar.gz"],
)

proto_library(
    name = "annotations",
    srcs = {"google/api/annotations.proto": ":archive[google/api/annotations.proto]"},
    visibility = ["PUBLIC"],
    deps = [
        ":http",
        "//protobuf:descriptor",
    ],
)

proto_library(
    name = "bytestream",
    srcs = {"google/bytestream/bytestream.proto": ":archive[google/bytestream/bytestream.proto]"},
    visibility = ["PUBLIC"],
)

proto_library(
    name = "client",
    srcs = {"google/api/client.proto": ":archive[google/api/client.proto]"},
    visibility = ["PUBLIC"],
    deps = [
        ":launch_stage",
        "//protobuf:descriptor",
        "//protobuf:duration",
    ],
)

proto_library(
    name = "field_behavior",
    srcs = {"google/api/field_behavior.proto": ":archive[google/api/field_behavior.proto]"},
    visibility = ["PUBLIC"],
    deps = ["//protobuf:descriptor"],
)

proto_library(
    name = "http",
    srcs = {"google/api/http.proto": ":archive[google/api/http.proto]"},
    visibility = ["PUBLIC"],
)

proto_library(
    name = "launch_stage",
    srcs = {"google/api/launch_stage.proto": ":archive[google/api/launch_stage.proto]"},
    visibility = ["PUBLIC"],
)

proto_library(
    name = "operations",
    srcs = {"google/longrunning/operations.proto": ":archive[google/longrunning/operations.proto]"},
    visibility = ["PUBLIC"],
    deps = [
        ":annotations",
        ":client",
        ":field_behavior",
        ":status",
        "//protobuf:any",
        "//protobuf:descriptor",
        "//protobuf:duration",
        "//protobuf:empty",
    ],
)

proto_library(
    name = "status",
    srcs = {"google/rpc/status.proto": ":archive[google/rpc/status.proto]"},
    visibility = ["PUBLIC"],
    deps = ["//protobuf:any"],
)
