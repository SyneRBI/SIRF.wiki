# Docker

Docker is a low-overhead, container-based replacement for virtual machines (VMs).

This works best on a linux system due to

1. Possibility to get CUDA support within the container
2. X11 windows displayed natively without needing e.g. a vnc server or desktop in the container

## Prerequisites

- Docker
    + The free [Community Edition (CE)](https://www.docker.com/community-edition) is sufficient
- optional: [docker-compose](https://github.com/docker/compose/releases)
- The [SIRF-SuperBuild repository](https://github.com/CCPPETMR/SIRF-SuperBuild)

## SIRF Installation

```sh
SIRF-SuperBuild$ docker-compose create
```

## Usage

```sh
SIRF-SuperBuild$ docker-compose start -ai sirf
(py2) sirfuser@hash:~$ gadgetron &  # start gadgetron
(py2) sirfuser@hash:~$ python SIRF-SuperBuild/BUILD/INSTALL/SIRF/examples/Python/MR/fully_sampled_recon.py
```