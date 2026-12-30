# Windows launchers in this fork

The fork tracks [astral-sh/uv](https://github.com/astral-sh/uv). This review covers the sync
through [26bb5c78](https://github.com/astral-sh/uv/commit/26bb5c78b06c26b55bf29f766eeb5ab703ad0f1d).

## Managed virtual environments

Upstream [#19235](https://github.com/astral-sh/uv/pull/19235) fixed the original console flash
reported in [fork issue #1](https://github.com/joelvaneenwyk/uv/issues/1). It supersedes the
launcher selection in [fork PR #2](https://github.com/joelvaneenwyk/uv/pull/2). Managed Windows
environments that follow a minor-version link now pair a windowed launcher with the base
`pythonw.exe`. The free-threaded alias uses the same target. The upstream integration tests
check the target paths in both cases.

## GUI scripts and missing interpreters

[Fork PR #3](https://github.com/joelvaneenwyk/uv/pull/3) added `CREATE_NO_WINDOW` for GUI
launchers that start a console process. Upstream does not set this flag. This fork now uses
upstream's trampoline source and all six corresponding executables together, including the
[handle inheritance fix](https://github.com/astral-sh/uv/pull/22977).

When a GUI script falls back to `python.exe` because the adjacent windowed interpreter is
missing, the installer warns and the child may open a console. This is separate from the
managed virtual environment case above. A managed `pythonw.exe` launcher points directly at
the base `pythonw.exe` and requires that file to exist.

## Verification

The portable test checks the Windows executable subsystem of each prebuilt launcher for i686,
x86_64 and aarch64. On Windows, a second test checks the generated Python and script launchers.
A correct subsystem alone cannot guarantee that the child process will run without a console.

```shell
cargo test --locked -p uv-trampoline-builder pe_subsystem_tests
cargo test --locked -p uv-install-wheel test_script_executable
```

For local development, `task` builds and copies launchers using the crate's Rust toolchain.
For binaries intended for a commit, use `task trampoline:reproducible` on Linux or macOS.
It runs the [upstream build script](scripts/build-trampolines.sh), which uses Docker or Podman
and normalizes the executable headers. See the [build instructions](crates/uv-trampoline/README.md).
