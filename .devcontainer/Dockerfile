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

# The tag must stay in sync with bazel_dep(score_devcontainer, ...) in
# MODULE.bazel: .devcontainer/run-tool falls back to that module to run tools,
# so image and Bazel dependency have to be the same version. Bump both together.
FROM ghcr.io/eclipse-score/devcontainer:v1.15.0

# Docker Desktop on Windows bind-mounts the checkout through a 9p/drvfs share
# that reports every file as owned by root, while the devcontainer runs as
# `vscode`. Git treats such a checkout as "dubious ownership" and refuses to
# work, which makes the `s-core-local` feature fail in its postCreateCommand:
#
#   Enable pre-commit hooks ... failed with exit code 1
#   An error has occurred: FatalError: git failed. Is it installed,
#   and are you in a Git repository directory?
#
# The same share also hands a Windows checkout, which the host keeps with
# `core.autocrlf=true`, to the container with CRLF line endings. Without the
# second setting `git status` reports every text file as modified and the
# formatting hooks would rewrite the whole tree. `input` normalises on commit
# only, so nothing on disk changes.
#
# Both settings only compensate for the mount: on a Linux host the checkout is
# already owned by the container user and stored with LF, so they are no-ops.
RUN git config --system --add safe.directory '*' \
 && git config --system core.autocrlf input
