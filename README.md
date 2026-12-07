<!--
*******************************************************************************
Copyright (c) 2026 Contributors to the Eclipse Foundation

See the NOTICE file(s) distributed with this work for additional
information regarding copyright ownership.

This program and the accompanying materials are made available under the
terms of the Apache License Version 2.0 which is available at
https://www.apache.org/licenses/LICENSE-2.0

SPDX-License-Identifier: Apache-2.0
*******************************************************************************
-->

# C++ Bazel Module Template

A C++-only skeleton for Eclipse S-CORE style modules: Bazel 8.8.2 as the build
system, a devcontainer as the tool environment, GoogleTest for unit and
integration tests, and Sphinx-Needs based documentation.

The repository started as a copy of
[eclipse-score/module_template](https://github.com/eclipse-score/module_template)
and has been reduced to its C++ parts, see
[What was removed from the upstream template](#what-was-removed-from-the-upstream-template).

> **State:** scaffolding. `score/component_example` is a placeholder for real
> module code, and all GitHub workflows are disabled (archived under
> `.github/workflows.disabled/`).

## Requirements

| Requirement | Notes |
| --- | --- |
| OS | Linux x86_64, either as the host or as the devcontainer. The registered C++ toolchains are Linux GCC 12.2.0; Windows and macOS hosts are not supported build platforms. |
| Bazel | 8.8.2, pinned in `.bazelversion` (bazelisk resolves it automatically) |
| Compiler | GCC 12.2.0 from `@score_gcc_x86_64_toolchain`, fetched by Bazel |
| JDK | 17, remote JDK, configured in `.bazelrc` |

## Development container

`.devcontainer/` builds the S-CORE devcontainer image, which ships bazelisk,
buildifier, yamlfmt, GCC and the QNX helper tooling. The image tag and the Bazel
dependency must stay in sync, because `.devcontainer/run-tool` aligns tool
versions through that module:

```text
.devcontainer/Dockerfile   ghcr.io/eclipse-score/devcontainer:v1.15.0
MODULE.bazel               bazel_dep(name = "score_devcontainer", version = "1.15.0")
```

Open the repository inside the container:

- **VS Code:** install the *Dev Containers* extension, then run
  *Dev Containers: Reopen in Container*.
- **Dev Containers CLI:** `npm install -g @devcontainers/cli`, then
  `devcontainer up --workspace-folder .` and
  `devcontainer exec --workspace-folder . bash`.
- **Plain Docker:** `docker build -t s-core-dev .devcontainer`, then run a
  container with this checkout mounted at `/workspaces/<name>` and `-w` pointing
  there.

### Windows hosts

Docker Desktop shares the checkout through a 9p/drvfs mount, so inside the
container every file looks owned by `root`, and a host checkout made with
`core.autocrlf=true` arrives with CRLF line endings. Git rejects such a tree as
*dubious ownership*, which is what makes the `s-core-local` feature abort with
`Enable pre-commit hooks ... failed with exit code 1`, and it reports every text
file as modified. The image therefore sets, system-wide and inside the container
only:

```text
safe.directory = *        # trust the bind-mounted checkout
core.autocrlf  = input    # normalise CRLF on commit, leave files untouched
```

Both are no-ops on a Linux host. They live in the `Dockerfile`, so rebuild the
container (*Dev Containers: Rebuild Container*) after they change.

`.devcontainer/run-tool <tool>` starts a pinned tool with a three-step fallback:
inside the container it uses the tool from `PATH` (the version this image ships);
on the host it prefers a local install unless `--strict` is passed; otherwise it
runs `bazel run @score_devcontainer//tools:<tool>`. When nothing is available it
exits with 127 instead of silently doing nothing.

```sh
.devcontainer/run-tool buildifier -mode=check BUILD
.devcontainer/run-tool yamlfmt -lint .
```

## Build

```sh
# Everything in the module: component library, both test binaries and the
# component docs bundle.
bazel build --config=score-linux-x86_64 //score/...

# Just the component library.
bazel build --config=score-linux-x86_64 //score/component_example:component_example

# Fast sanity check: analyse the whole target graph without executing actions.
bazel build --nobuild //...
```

Always pass `--config`; without it Bazel autodetects the host toolchain and the
S-CORE toolchain, sanitizer features and platform settings are not applied.

## Test

`test --test_output=errors` is already set in `.bazelrc`, so failing tests print
their output.

```sh
# All tests of the module.
bazel test --config=score-linux-x86_64 //score/...

# Individually.
bazel test --config=score-linux-x86_64 //score/component_example:component_example_unit_tests
bazel test --config=score-linux-x86_64 //score/component_example:component_example_component_integration_tests
bazel test --config=score-linux-x86_64 //score/tests:feature_integration_tests_cpp
```

| Test target | Kind | Source |
| --- | --- | --- |
| `//score/component_example:component_example_unit_tests` | unit test (GoogleTest) | `score/component_example/src/component_example_test.cpp` |
| `//score/component_example:component_example_component_integration_tests` | component integration test | `score/component_example/tests/component_example_test.cpp` |
| `//score/tests:feature_integration_tests_cpp` | feature integration test | `score/tests/test_main.cpp` |

## Sanitizers

The sanitizer configurations come from `score_cpp_policies` and are combined
with a platform configuration:

```sh
bazel test --config=score-linux-x86_64 --config=asan //score/...
```

Available: `asan`, `ubsan`, `lsan`, `tsan`, `asan_ubsan_lsan`, `tsan_ubsan`.
Each sets its own `--platform_suffix`, so sanitizer builds do not clobber the
normal output tree.

## Documentation

The docs are built with the `docs()` macro of
[docs-as-code](https://github.com/eclipse-score/docs-as-code). The root `BUILD`
points it at `docs/`, and the component documentation is mounted into it through
`docs_bundle` (`score/component_example/docs` → `components/component_example`).

```sh
bazel run //:docs            # build the HTML documentation
bazel run //:docs_check      # build the Sphinx-Needs inventory, validates needs
bazel run //:docs_link_check # check external links
bazel run //:live_preview    # local preview server (sphinx-autobuild)
bazel run //:ide_support     # create .venv_docs for editor support
```

Python is only needed for these: `@score_docs_as_code` brings its own
`rules_python`, registers the 3.12 and 3.14 toolchains and creates the
`docs_as_code_hub_env` pip hub. `MODULE.bazel` additionally registers a default
**3.12** toolchain, because that hub only ships `cp312`/`cp314` wheels — without
it, every docs target fails analysis with
`No matching wheel for current configuration's Python version`.

## Formatting, copyright and lockfile

```sh
bazel test //:format.check     # buildifier (Starlark) + yamlfmt
bazel run  //:format.fix
bazel run  //:copyright-check  # SPDX header check
bazel run  //:copyright-fix
bazel mod tidy                 # keep MODULE.bazel and its lockfile in sync
bazel mod deps --lockfile_mode=error
```

`//:format.check` and `//:format.fix` are tagged `manual`, so they are not part
of `//...` and have to be requested explicitly. C++ formatting is deliberately
not enabled: `use_format_targets()` maps `cpp` to
`@llvm_toolchain//:clang-format`, and the LLVM toolchain registered here does not
declare that target.

## Project structure

| File/Folder | Description |
| --- | --- |
| `README.md` | This file |
| `score/` | Module code: components, unit and integration tests |
| `score/component_example/` | Example component (library, tests, docs) |
| `score/tests/` | Feature integration tests |
| `docs/` | Sphinx documentation: module, features, components, release notes |
| `BUILD`, `MODULE.bazel`, `.bazelrc` | Build configuration and root targets |
| `score.bazelrc/` | S-CORE toolchain configuration (maintained centrally upstream) |
| `project_config.bzl` | Project metadata for language-aware Bazel macros |
| `.devcontainer/` | Container image and the `run-tool` launcher |
| `.vscode/` | Recommended editor settings |
| `.github/workflows.disabled/` | Archived CI pipelines, see its `README.md` |
| `LICENSE`, `LICENSES/`, `NOTICE`, `REUSE.toml` | Licensing and REUSE metadata |

## Build configurations

Defined in `score.bazelrc/score_toolchain.bazelrc`; `_score_common` selects the
Linux host platform and the GCC x86_64 toolchain.

| Config | Target platform / toolchain |
| --- | --- |
| `score-linux-x86_64` | x86_64 Linux, `@score_gcc_x86_64_toolchain` |
| `score-linux-aarch64` | aarch64 Linux, `@score_gcc_aarch64_toolchain` |
| `score-qnx-x86_64` | QNX SDP 8.0 x86_64, qcc + ifs toolchain |
| `score-qnx-aarch64` | QNX SDP 8.0 aarch64, qcc + ifs toolchain |
| `score-eb-aarch64` | EB clfsa aarch64 SDK 2.0.0-beta2 |
| `score-autosd-x86_64`, `score-autosd-aarch64` | AutoSD 10, PIC enabled |

Local, uncommitted settings can go into `user.bazelrc`, which `.bazelrc`
imports if present (it is git-ignored).

## Making it yours

1. `MODULE.bazel`: rename `module(name = "score_module_template")`.
2. Root `BUILD`: set `project = "..."` and `project_url = "..."` in the `docs()`
   call (`Module Template Project` is still the upstream placeholder).
3. `project_config.bzl`: set `asil_level` and keep `source_code = ["cpp"]`.
4. Add your own package under `score/<your_module>/` and replace
   `score/component_example` as a template for its `BUILD` files, tests and docs.

## What was removed from the upstream template

The upstream repository is a C++ *and* Rust template with a full S-CORE CI
setup. The following was dropped because this module is C++ only:

- **Rust:** `score/tests/test_main.rs`, the `rust_test` target, the
  `examples/Cargo.lock` filegroup, the Rust toolchain registration
  (`score_toolchains_rust`, the Ferrocene extension) and the explicit
  `rules_rust` pin. `rules_rust` is still resolved transitively through
  `score_tooling`, which is fine because no Rust target is built here.
- **Python tooling:** `pyproject.toml`, the ruff / basedpyright recommendations,
  the Python editor settings and the unused `module_template_docs_hub_env` pip
  hub. Only the default Python 3.12 toolchain remains, as the docs require it.
- **`examples/`:** the Sphinx-Needs architecture modelling demo.
- **License checking:** `dash_license_checker` and the workflow that ran it. The
  macro only accepts `cargo` or `requirements` dependency files, so a C++-only
  module has no manifest to feed it.
- **CI and repository governance:** `on-pr.yml`, `docs.yml`, `docs-publish.yml`,
  `on-daily.yml` and `sync-template.yml` were moved to
  `.github/workflows.disabled/`; `dependabot.yml`, `CODEOWNERS`, the gitlint
  action, the template-sync ignore list and `CONTRIBUTION.md` were deleted.

`score.bazelrc/` is a centrally maintained file upstream. The Rust parts were
removed there as well; local deviations are marked with comments in that file.

## `project_config.bzl`

Metadata read by language-aware Bazel macros:

```starlark
PROJECT_CONFIG = {
    "asil_level": "QM",  # or "ASIL-A", "ASIL-B", ...
    "source_code": ["cpp"],
}
```

## License

Apache License 2.0, see `LICENSE` and `LICENSES/`. The repository is REUSE
compliant; file headers are checked with `bazel run //:copyright-check`.
