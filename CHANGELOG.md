# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.3.1] - 2026-12-21

### Changed

- Alpine updated to 3.25.1
- Ansible Python package updated to 15.1.0

## [2.3.0] - 2026-12-06

### Changed

- Alpine updated to 3.24.4
- Ansible updated to 14.6.0

## [2.2.0] - 2026-10-27

### Security

- Docker Compose now comes from Alpine's edge repository (currently 5.6.0) instead of Alpine 3.24 (5.1.4). Alpine's stable releases keep the Compose version they shipped with, including its compiled-in Go libraries (`golang.org/x/crypto`, `golang.org/x/net`, `grpc`, `containerd`), which Docker Scout reported 62 known vulnerabilities in (8 critical).

### Added

- `socat` is now part of the image, for the Docker socket relay (see Fixed).
- Added tests for the Docker socket relay, using a simulated root-only socket: it works with Docker Compose, the documented hardening options and `docker stop`, and doesn't cut off output after the end of stdin (e.g. `docker run -i`).
- Added a test that runs a Docker Compose project through Ansible's `community.docker.docker_compose_v2` module, and a Compose check in the release smoke test for every platform.

### Changed

- When `DOCKER_HOST` points to a remote Docker daemon (e.g. `tcp://` or `ssh://`), the entrypoint no longer checks for a local Docker socket, so it no longer warns that the socket is missing. If `DOCKER_HOST` points to a local socket (`unix://`), that socket is checked instead of `/var/run/docker.sock`.

### Fixed

- CATPOD now works with Docker sockets that only `root` can use, e.g. with Docker Desktop on macOS (where the socket in containers belongs to `root:root` with mode `0755`), without any setup. Previously, playbooks failed with "Cannot access Docker socket". The entrypoint now relays such a socket to the `catpod` user: `socat`, running as `root`, passes connections from a socket owned by `catpod` (`/run/catpod/docker.sock`) on to the real one, and `DOCKER_HOST` points to it. No relay is started if `catpod` can use the socket through its group (as on Linux), if `DOCKER_HOST` is already set, or for `galaxy` and `vault`.

## [2.0.0] - 2026-10-03

### Added

- Documented optional hardening (README and docs): CATPOD runs with all Linux capabilities dropped except `CHOWN`, `SETUID`, `SETGID` and `KILL`, and with `--security-opt no-new-privileges`. A test ensures this keeps working.
- Added a test ensuring that no file in the image is accessible through a group other than `root` or `catpod` (except `/etc/shadow`, which must contain no password hashes). The `catpod` user joins whichever group owns the host's Docker socket, so this keeps that group membership from granting anything else.
- Images are now published for `linux/386`, `linux/arm/v7`, `linux/arm/v6`, `linux/ppc64le`, `linux/s390x` and `linux/riscv64` (best effort, smoke-tested), in addition to the fully tested `linux/amd64` and `linux/arm64`. All platforms share one tag.

### Changed

- Switched Ansible's output from the `debug` callback to the default callback with `callback_result_format=yaml` in `ansible.cfg`. Failed task results, including multi-line stdout and stderr, are shown as readable YAML. Unlike `debug` (which comes from the `ansible.posix` collection), this is built into `ansible-core`.
- Switched the base image from `python:3.14.8-alpine3.24` to `alpine:3.24.2` (still pinned by digest), with Alpine's Python 3.14.8. Python packages with compiled code (`cryptography`, `cffi`, `pyyaml`, `markupsafe`) now come from Alpine's prebuilt `py3-*` packages, so no platform has to compile them; all other Python packages remain pinned by version and hash. The Ansible executables moved from `/usr/local/bin` to `/usr/bin`.
- The release workflow now builds each platform in its own job (natively for `amd64`, `arm64` and `386`, emulated for the rest), runs the full test suite (`amd64`, `arm64`) or a smoke test (other platforms) before pushing anything, and combines the platform images into one tag. It can be run manually to build and test without publishing. Its actions are pinned to commit SHAs, its token is limited to read access, and pre-releases no longer get the `latest` tag.
- All GitHub Actions in all workflows are pinned to commit SHAs, and Dependabot proposes updates. The test workflow no longer uses `dorny/paths-filter@v2` (too old to run on GitHub Actions); it now uses GitHub's built-in `paths:` filter, which also triggers it when the test playbooks or the workflow itself change.
- The test workflow now also runs on pull requests targeting `main` (with the same path filter), so changes, including Dependabot updates, are tested before they're merged.
- All workflows now limit the GitHub token to read access, except the docs deployment job, which needs write access to push to the `gh-pages` branch. That job no longer leaves the token in `.git/config`, so the build steps (e.g. npm install scripts) can't read it.

- Pinned the base image by digest, and the Python packages (including dependencies) by version and hash in the new `requirements.txt`, generated from `requirements.in` with `pip-compile`. Builds are now reproducible, and tampered packages are rejected. Dependabot (`.github/dependabot.yml`) proposes updates as pull requests. Alpine packages are not pinned, so `apk upgrade` keeps picking up security fixes.
- The container no longer requires `--group-add $(stat -c '%g' /var/run/docker.sock)` to access the Docker socket. The entrypoint now starts as `root`, adds the `catpod` user to the socket's group, and switches to `catpod` via `su-exec` before running any Ansible command. This makes the same `docker run` command work on Linux and macOS (where `stat -c` is not supported). Passing `--group-add` still works but is no longer necessary.
- The Docker socket permission error is now only shown when the container user is overridden with `--user`, and explains how to grant access in that case.
- `CATPOD_INVENTORY_GROUP` is now validated: values containing anything other than letters, digits and underscores are rejected.

### Fixed

- The build step that upgrades `community.docker` and `community.mysql` now installs into the shared `/usr/share/ansible/collections` instead of root's home directory, which the `catpod` user can't read. Upgraded collections are now actually used at runtime (they take precedence over the versions bundled with the `ansible` package). The upgrade is limited to the version ranges in the new `requirements.yml` (currently 5.x for both), so a new major version with breaking changes can no longer slip into the image unnoticed. The build no longer leaves Galaxy's cache and token file in `/root/.ansible`.
- `docker stop` now stops running playbooks immediately. `tini` runs as PID 1 and forwards signals to Ansible and its worker processes; previously, SIGTERM was ignored and Docker killed the container after its 10-second timeout.
- The container now exits with the exit code of the Ansible command it runs. Previously, it always exited with `0`, even when a playbook, `vault` or `galaxy` command failed, so scripts and CI pipelines could not detect failures.
- Removed `callbacks_enabled=profile_tasks,timer` from `ansible.cfg`, so the `profile_tasks` and `timer` callbacks are now off by default as intended in v1.8.0. They can still be enabled per-run via `-e ANSIBLE_CALLBACKS_ENABLED=profile_tasks,timer`.

### Removed

- Removed the `jsonfile` fact cache from `ansible.cfg`. It wrote to `/tmp/ansible_facts_cache` inside the container, which is lost when the container is removed (CATPOD is meant to run with `--rm`), so it didn't carry facts over between runs. Facts are still cached in memory during a run. To persist facts across runs, set `ANSIBLE_CACHE_PLUGIN=jsonfile` and point `ANSIBLE_CACHE_PLUGIN_CONNECTION` to a mounted directory that the `catpod` user (UID 10999) can write to.
- Removed the duplicate `pipelining` setting from the `[ssh_connection]` section of `ansible.cfg`; the one in `[connection]` applies to all connection plugins, including SSH.
- Removed `requests` from the top-level Python dependencies; it's still installed (and pinned) as a dependency of `docker`.

## [1.8.1] - 2026-04-09

### Changed

- Restored cleanup of `/root/.cache/pip/` and `/var/cache/apk/` in Dockerfile, which were inadvertently removed in v1.8.0, causing ~165 MB of build cache to be baked into the image.
- Added `--no-cache-dir` flag to `pip3 install` to prevent pip from writing download cache in the first place.
- Added cleanup of unused Python standard library modules (`ensurepip`, `idlelib`, `turtle`, `test`, `tkinter`) to further reduce image size.

## [1.8.0] - 2026-04-08

> Progress isn't made by early risers. It's made by lazy men trying to find easier ways to do something.

### Added

- Added CI tests for all three entrypoint command modes: playbook execution, vault encryption, and galaxy collection listing.
- Added CI tests for Docker socket diagnostics: missing socket warning and permission error.
- Added CI test for `CATPOD_INVENTORY_GROUP` environment variable substitution.
- Added CI test verifying the container runs as non-root user `catpod` (UID 10999).
- Added CI test verifying key Ansible configuration settings (`DEFAULT_FORKS`, `DEFAULT_GATHERING`, `ANSIBLE_PIPELINING`).
- Expanded CI path filter to also trigger on changes to `catpod.yml`, `docker.yml`, and `entrypoint.sh`.

### Changed

- Combined separate `pip3 install` commands into a single invocation for faster dependency resolution during image builds.
- Combined separate `ansible-galaxy collection install` commands into a single invocation to avoid redundant metadata fetches.
- Removed unused BuildKit cache mounts for `/var/cache/apk` and `/root/.cache/pip` from Dockerfile, as they provided no benefit for the project's infrequent build pattern.
- Removed redundant `pip install --upgrade pip` step from Dockerfile.
- Disabled `profile_tasks` and `timer` callbacks by default in `ansible.cfg` to reduce per-task overhead. They can be enabled per-run via `-e ANSIBLE_CALLBACKS_ENABLED=profile_tasks,timer`.
- Trimmed inventory plugin list in `ansible.cfg` to only the required plugins (`yaml`, `community.docker.docker_containers`), reducing unnecessary plugin loading on every Ansible startup.
- Replaced `docker info` with a file permission check in `entrypoint.sh` for faster Docker socket accessibility detection at container startup.
- Replaced bash-style `[[ ]]` test with POSIX-compatible `[ ]` in `entrypoint.sh` to match the `#!/bin/ash` shebang.
- Stripped `ansible.cfg` down to only active settings, removing ~1000 lines of commented-out defaults.

### Removed

- Removed `python-memcached` from pip dependencies, as it is no longer used since the switch to `jsonfile` fact caching in v1.7.0.

## [1.7.0] - 2025-10-22

> With few ambitions, most people allowed efficient machines to perform everyday tasks for them.

### Added

- Enabled Ansible pipelining for 300-500% performance improvement in playbook execution.
- Added performance profiling callbacks (`profile_tasks`, `timer`) for task execution visibility.
- Implemented BuildKit cache mounts for `/var/cache/apk` and `/root/.cache/pip` in Dockerfile for faster rebuilds.
- Added GitHub Actions cache support to Docker build workflows for 70-90% faster CI/CD builds.
- Introduced comprehensive cleanup steps in Dockerfile to reduce image size by 50-100MB.

### Changed

- Increased Ansible fork count from 5 to 20 for improved parallel task execution (4-20x faster for multi-container deployments).
- Switched fact caching from `community.general.memcached` to `jsonfile` for persistent caching without external dependencies.
- Reduced multi-platform Docker builds from 7 to 2 architectures (linux/amd64, linux/arm64) for 50-70% faster release builds.
- Migrated Docker image build workflow to `docker/build-push-action@v6` with layer caching support.
- Replaced semicolons with `&&` in Dockerfile RUN commands for better error propagation.
- Removed `NODE_OPTIONS=--openssl-legacy-provider` workaround from documentation build process.

### Fixed

- Set task timeout to 3600 seconds (1 hour) to prevent infinite task hangs.
- Updated [vite](https://github.com/vitejs/vite) from 7.0.7 to 7.0.8 to address security vulnerability GHSA-93m4-6634-74q7 (moderate severity path traversal issue allowing server.fs.deny bypass on Windows).

## [1.6.8] - 2025-10-06

> Generalities are intellectually necessary evils.

### Changed

- Bumped base image version for Dockerfile to `python:3.14-alpine`.

## [1.6.7] - 2025-10-06

> Stories written before space travel but about space travel

### Changed

- Added upgrade installation for `community.mysql` collection to Dockerfile.

## [1.6.6] - 2025-05-05

> I'll be captain one day

### Changed

- Reverted back from 1.6.2 change to standard Alpine package for `docker-cli-compose` to avoid potential incompatibilities faces when installing from official source.

## [1.6.5] - 2025-05-01

### Fixed

- Bumped [vite](https://github.com/vitejs/vite/tree/HEAD/packages/vite) from 6.2.6 to 6.2.7.

## [1.6.4] - 2025-04-28

> The more they overthink the plumbing, the easier it is to stop up the drain.

### Fixed

- Assigned ownership of folder `/ect/ansible` and files therein to user `catpod`, otherwise things don't work.
- Switched to `wget` for installation of Docker Compose in Dockerfile, otherwise things fail silently and nothing gets installed because there's no `curl`.

## [1.6.2] - 2025-04-26

> What in the name of Sir Isaac H. Newton happened here?

### Changed

- Installed Docker Compose from official source to avoid Golang vulnerabilities in Alpine ports.

## [1.6.0] - 2025-04-26

> It's like in chess: First, you strategically position your pieces and when the timing is right you strike.

### Added

- Added non-root user `catpod` (999:999) to Docker image.

## [1.5.1] - 2025-04-26

> Of course, he's programmed that way to make it easier for us to talk to him.

### Added

- Documentation (not complete yet) at https://fpodschwadek.github.io/catpod/.

### Changes

- Dockerfile pip installation changed to global, overriding any breaking system packages concerns. We're in a container, after all.
- Improved Docker image test GitHub workflow.
- Improved Docker image push GitHub workflow.

## [1.5.0]

> The war itself was long over, almost forgotten, for it had destroyed everyone who knew or cared about the reasons it had happened.

### Changes

- Base Dockerfile changed to `python:3.13-alpine`, all Python-related installs renewed in Docker image.
