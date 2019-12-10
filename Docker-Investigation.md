This page describes how to build a Docker container for the Magic Lantern host development environment targeting the Ubuntu 16.04 64-bit platform.

# Table of Contents
  * [Install Docker](#install-docker)
  * [Build Magic Lantern SDK Docker Image](#build-magic-lantern-sdk-docker-image)
  * [Run Magic Lantern SDK Docker Container](#run-magic-lantern-sdk-docker-container)

# Install Docker

Use the instructions found on the [Get Docker CE for Ubuntu](https://docs.docker.com/install/linux/docker-ce/ubuntu/) web page to install Docker.

Also, use the instructions on [Post-installation steps for Linux](https://docs.docker.com/install/linux/linux-postinstall) to manage docker as a non-root user.

# Build Magic Lantern SDK Docker Image

To build a docker image for Magic Lantern SDK, do the following:

~~~~~
$ cd $MLE_HOME/build/docker
$ docker build --rm -t <tag> .
~~~~~

where _\<tag\>_ is the docker tag for the image. For example, "_**docker build --rm -t wizzerworks/v0.0.1 .**_"

To verify that the docker image was built, use:

~~~~~
$ docker image ls -a
~~~~~

You should see the new image listed with the \<tag\> that was specified in the build command.

# Run Magic Lantern SDK Docker Container

To run the docker image built above, do the following:

~~~~~
docker run -t -i wizzerworks/v0.0.1 bash
~~~~~

This will run a _bash_ shell in the new Magic Lantern SDK container.