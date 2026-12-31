load("@rules_proto//rules:defs.bzl", "proto_library")

http_archive(
    name = "archive",
    sha256 = "fbfd0564e57fd33dc5222e6578540413ec3712ad9276f3089cd73ada282b3b82",
    size_bytes = 192949,
    strip_prefix = "remote-apis-034bc9824afeab094f450f8696e9fb133881f918",
    sub_targets = [
        "build/bazel/remote/execution/v2/remote_execution.proto",
        "build/bazel/semver/semver.proto",
    ],
    urls = ["https://github.com/bazelbuild/remote-apis/archive/034bc9824afeab094f450f8696e9fb133881f918.tar.gz"],
)

proto_library(
    name = "remote_execution",
    srcs = {"build/bazel/remote/execution/v2/remote_execution.proto": ":archive[build/bazel/remote/execution/v2/remote_execution.proto]"},
    visibility = ["PUBLIC"],
    deps = [
        ":semver",
        "//googleapis:annotations",
        "//googleapis:operations",
        "//googleapis:status",
        "//protobuf:any",
        "//protobuf:duration",
        "//protobuf:timestamp",
        "//protobuf:wrappers",
    ],
)

proto_library(
    name = "semver",
    srcs = {"build/bazel/semver/semver.proto": ":archive[build/bazel/semver/semver.proto]"},
    visibility = ["PUBLIC"],
)
