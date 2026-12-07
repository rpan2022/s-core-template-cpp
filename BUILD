# *******************************************************************************
# Copyright (c) 2026 Contributors to the Eclipse Foundation
#
# See the NOTICE file(s) distributed with this work for additional
# information regarding copyright ownership.
#
# This program and the accompanying materials are made available under the
# terms of the Apache License Version 2.0 which is available at
# https://www.apache.org/licenses/LICENSE-2.0
#
# SPDX-License-Identifier: Apache-2.0
# *******************************************************************************

load("@score_docs_as_code//:docs.bzl", "docs")
load("@score_tooling//:defs.bzl", "copyright_checker", "setup_starpls", "use_format_targets")

setup_starpls(
    name = "starpls_server",
    visibility = ["//visibility:public"],
)

copyright_checker(
    name = "copyright",
    srcs = [
        "score",
        "//:BUILD",
        "//:MODULE.bazel",
    ],
    config = "@score_tooling//cr_checker/resources:config",
    template = "@score_tooling//cr_checker/resources:templates",
    visibility = ["//visibility:public"],
)

# Add target for formatting checks.
# Only keep the formatters that apply to this repository: it has no Rust and no
# Python sources, and score_tooling's "cpp" mapping points at
# @llvm_toolchain//:clang-format, which is not declared by the registered LLVM
# toolchain in this module.
use_format_targets(
    languages = [
        "starlark",
        "yaml",
    ],
)

docs(
    bundles = [
        {
            "bundle": "//score/component_example:docs",
            "mount_at": "components/component_example",
        },
        {
            "bundle": "//examples:docs",
            "mount_at": "examples",
        },
    ],
    external_needs = [
        "@score_process_description//:needs_json",
    ],
    project = "Module Template Project",
    project_url = "https://eclipse-score.github.io/module_template/",
    source_dir = "docs",
)
