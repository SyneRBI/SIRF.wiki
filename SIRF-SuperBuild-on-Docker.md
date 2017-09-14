# Docker

Docker is a low-overhead, container-based replacement for virtual machines (VMs).

This works best on a linux system due to

1. Possibility to get CUDA support within the container
2. X11 windows displayed natively without needing e.g. a vnc server or desktop in the container
3. Really short installation instructions (see below)

## Prerequisites

- Docker
    + The free [Community Edition (CE)](https://www.docker.com/community-edition) is sufficient
    + [docker-compose](https://github.com/docker/compose/releases)
- The [SIRF-SuperBuild repository](https://github.com/CCPPETMR/SIRF-SuperBuild)

## SIRF Installation

```sh
SIRF-SuperBuild$ docker-compose create
```

Well, that was easy. This will have pulled `ubuntu:16.04`, and fetched and built `SIRF` and all its dependencies into an image tagged in docker as `ccppetmr/sirf`.

## Usage

```sh
SIRF-SuperBuild$ docker-compose start -ai sirf
(py2) sirfuser@hash:~$ gadgetron &  # start gadgetron
(py2) sirfuser@hash:~$ python SIRF-SuperBuild/INSTALL/SIRF/examples/Python/MR/fully_sampled_recon.py
```