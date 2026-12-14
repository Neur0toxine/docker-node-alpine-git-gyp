# Node.js with Git Dockerfile

[![Docker Automated build](https://img.shields.io/docker/automated/neur0toxine/node-alpine-git-gyp.svg)](https://hub.docker.com/r/neur0toxine/node-alpine-git-gyp/)
[![buildx Status](https://github.com/Neur0toxine/docker-node-alpine-git-gyp/workflows/buildx/badge.svg)](https://github.com/Neur0toxine/docker-node-alpine-git-gyp/actions?query=workflow%3Abuildx)
[![Lint Dockerfiles](https://github.com/Neur0toxine/docker-node-alpine-git-gyp/workflows/Lint%20Dockerfiles/badge.svg)](https://github.com/Neur0toxine/docker-node-alpine-git-gyp/actions?query=workflow%3A%22Lint+Dockerfiles%22)

Alpine-based Node.js LTS images with Git and build tools for node-gyp.

## What's included

- Node.js 22 (Jod), 24 (Krypton) or 26 (Lithium)
- npm
- yarn
- Bash
- Git
- OpenSSH
- Python 3.x (for node-gyp)
- g++ (for node-gyp)
- make
- pkgconfig

### Tags and platforms

| Tags | Linux architectures |
| --- | --- |
| `22`, `jod` | amd64, arm64, s390x, arm/v7, arm/v6 |
| `24`, `krypton` | amd64, arm64, s390x |
| `26`, `lithium`, `latest` | amd64, arm64 |

`latest` now tracks Node.js 26. Use `22` for 32-bit ARM or `22` or `24` for s390x.

---

Originally built by (c) Tim Brust and contributors. Released under the MIT license.
I've only added python and some build-utils on top of existing images.
