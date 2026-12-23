This page describes how to build a Docker image for the Magic Lantern host development environment targeting the Ubuntu 24.04 64-bit platform.

## Table of Contents
  * [Install Docker](#install-docker)
  * [Build Magic Lantern SDK Docker Image](#build-magic-lantern-sdk-docker-image)
  * [Run Magic Lantern SDK Docker Container](#run-magic-lantern-sdk-docker-container)

# Install Docker

Use the instructions found on the [Get Docker CE for Ubuntu](https://docs.docker.com/install/linux/docker-ce/ubuntu/) web page to install Docker. Use the "_Install using the repository_" instuctions.

Also, use the instructions on [Post-installation steps for Linux](https://docs.docker.com/install/linux/linux-postinstall) to manage docker as a non-root user.

# Build Magic Lantern SDK Docker Image

To build a docker image for Magic Lantern SDK, do the following:

~~~~~
$ cd $MLE_HOME/build/docker
$ docker build --rm -t <tag> .
~~~~~

where _\<tag\>_ is the docker tag for the image. For example, "_**docker build --rm -t wizzerworks:v0.0.1 .**_"

To verify that the docker image was built, use:

~~~~~
$ docker image ls -a
~~~~~

You should see the new image listed with the \<tag\> that was specified in the build command.

The Dockerfile is based on Ubuntu 24.04. During the build it:

* installs the build dependencies with `apt`;
* builds and installs the Coin, SoXt and simage libraries into `/usr/local` using CMake;
* clones the Magic Lantern repositories from GitHub (the default branch of each, so the machine needs network access and the image reflects the sources at the time it is built);
* builds and installs the Magic Lantern SDK into `/opt/MagicLantern` using CMake (`make -f Makefile.cmake studio_install`), and then the mtea title (`make -f Makefile.titles mtea_install`).

The build takes several minutes. The environment variables `MLE_HOME`, `MLE_ROOT` and `MLE_WORKPRINTS` are set in the image, and `LD_LIBRARY_PATH` includes the Rehearsal libraries in `$MLE_ROOT/lib/rehearsal`. The Rehearsal player is installed as `$MLE_ROOT/bin/rehearsal/player`, which is not on the `PATH`.

# Run Magic Lantern SDK Docker Container

To run the docker image built above, do the following:

~~~~~
$ docker run --rm -t -i wizzerworks:v0.0.1 bash
~~~~~

This will run a _bash_ shell in the new Magic Lantern SDK container. When you exit the bash shell, the container will stop and be removed from the list of available containers.

# Run Magic Lantern null Title

The Magic Lantern null title may be executed from the Docker container.

First run the following command to allow X11 forwarding for your user:

~~~~~
$ xhost +local:
~~~~~

This is not persistent, so it must be run on the Host machine if the device is rebooted.

In order to execute the **null** title from within the docker container, the X11 DISPLAY variable must be set and the X11 UNIX socket must be available via a docker volume.

~~~~~
$ docker run --rm -t -i -e DISPLAY=${DISPLAY} -v /tmp/.X11-unix:/tmp/.X11-unix wizzerworks:v0.0.1 bash
$ root@da5629e37fd2: cd $MLE_HOME/Titles/null/rehearsal
$ root@da5629e37fd2: $MLE_ROOT/bin/rehearsal/player workprints/null.dwp
~~~~~

# Run Magic Lantern mtea Title

The Magic Lantern Moving Teapot (mtea) can be executed from the Docker container.

First run the following command to allow X11 forwarding for your user:

~~~~~
$ xhost +local:
~~~~~

This is not persistent, so it must be run on the Host machine if the host is rebooted.

In order to execute the **mtea** title from within the docker container, the X11 DISPLAY variable must be set and the X11 UNIX socket must be available via a docker volume.

~~~~~
$ docker run --rm -t -i -e DISPLAY=${DISPLAY} -v /tmp/.X11-unix:/tmp/.X11-unix wizzerworks:v0.0.1 bash
$ root@da5629e37fd2: cd $MLE_HOME/Titles/mtea/src
$ root@da5629e37fd2: $MLE_ROOT/bin/rehearsal/player mtea.dwp
~~~~~

# Docker Tips

The following tips are useful when working with Docker images and containers.

## List all exited containers

~~~~~
$ docker ps -aq -f status=exited
~~~~~

## Remove stopped containers

~~~~~
$ docker ps -aq --no-trunc -f status=exited | xargs docker rm
~~~~~

This command will not remove running containers, only an error message will be printed out for each of them.

## Remove dangling/untagged images

~~~~~
$ docker images -q --filter dangling=true | xargs docker rmi
~~~~~

## Remove containers created after a specific container

~~~~~
$ docker ps --since a1bz3768ez7g -q | xargs docker rm
~~~~~

## Remove containers created before a specific container

~~~~~
$ docker ps --before a1bz3768ez7g -q | xargs docker rm
~~~~~

## Use --rm for docker build

Use --rm together with docker build to remove intermediary images during the build process.