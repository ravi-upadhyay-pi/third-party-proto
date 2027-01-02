load("@rules_proto//rules:defs.weld", proto)

http_archive(
    name: "archive",
    sha256: "cb13c72ea0fe0644b3c76a805d241c40ca662cb3ce8a5ca9fc0e0d929d6c6f2b",
    size_bytes: 13928914,
    strip_prefix: "googleapis-c103646a1383cfaedcf3c4c8aa6a33f6c5b27bf5",
    sub_targets: {
        annotations: "google/api/annotations.proto",
        client: "google/api/client.proto",
        field_behavior: "google/api/field_behavior.proto",
        http: "google/api/http.proto",
        launch_stage: "google/api/launch_stage.proto",
        bytestream: "google/bytestream/bytestream.proto",
        operations: "google/longrunning/operations.proto",
        status: "google/rpc/status.proto",
    },
    urls: ["https://github.com/googleapis/googleapis/archive/c103646a1383cfaedcf3c4c8aa6a33f6c5b27bf5.tar.gz"],
)

proto.proto_library(
    name: "annotations",
    named_srcs: { "google/api/annotations.proto": ":archive[annotations]" },
    visibility: ["PUBLIC"],
    deps: [
        ":http",
        "//protobuf:descriptor",
    ],
)

proto.proto_library(
    name: "bytestream",
    named_srcs: { "google/bytestream/bytestream.proto": ":archive[bytestream]" },
    visibility: ["PUBLIC"],
)

proto.proto_library(
    name: "client",
    named_srcs: { "google/api/client.proto": ":archive[client]" },
    visibility: ["PUBLIC"],
    deps: [
        ":launch_stage",
        "//protobuf:descriptor",
        "//protobuf:duration",
    ],
)

proto.proto_library(
    name: "field_behavior",
    named_srcs: { "google/api/field_behavior.proto": ":archive[field_behavior]" },
    visibility: ["PUBLIC"],
    deps: ["//protobuf:descriptor"],
)

proto.proto_library(
    name: "http",
    named_srcs: { "google/api/http.proto": ":archive[http]" },
    visibility: ["PUBLIC"],
)

proto.proto_library(
    name: "launch_stage",
    named_srcs: { "google/api/launch_stage.proto": ":archive[launch_stage]" },
    visibility: ["PUBLIC"],
)

proto.proto_library(
    name: "operations",
    named_srcs: { "google/longrunning/operations.proto": ":archive[operations]" },
    visibility: ["PUBLIC"],
    deps: [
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

proto.proto_library(
    name: "status",
    named_srcs: { "google/rpc/status.proto": ":archive[status]" },
    visibility: ["PUBLIC"],
    deps: ["//protobuf:any"],
)
