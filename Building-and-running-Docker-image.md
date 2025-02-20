CSCS provides and maintains the [Container Engine](https://confluence.cscs.ch/spaces/KB/pages/776306695/Container+Engine) (CE), a set of tools to help users run containerized applications exploiting all the features of the underlying hardware.

> The Container Engine toolset is designed to enable computing jobs to seamlessly run inside Linux application containers, thus providing support for containerized user environments.

This how-to will walk through all the steps needed to configure the CE, create a Dockerfile, build and export the image, and finally run the image on a computing node. We will use PyTorch as a working example, starting from NVIDIA images catalog (NGC).

> [!note]
> To be able to pull images from NGC at the `nvcr.io` URL, you need a valid API key. You can get one by creating an account (or logging in to an existing one), going to "Setup", and generating a new API key.
> Once you have that, create a new file `~/.config/enroot/.credentials` and paste there the following content
> ```
> machine nvcr.io login $oauthtoken password <your-API-key>
> ```

### Preparing the Dockerfile
Move to a directory of your choice (preferably somewhere in your `$SCRATCH` folder) and create the following file name `Dockerfile`

```Dockerfile
ARG BASE_TAG=25.01-py3
FROM nvcr.io/nvidia/pytorch:$BASE_TAG

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y python3-venv && apt-get clean && rm -rf /var/lib/apt/lists/*
```

Before we can build the image from that Dockerfile, we need to configure the storage locations of Podman, the tool used to build a Docker image. Create the file ~/.config/containers/storage.conf` with this content:

```toml
[storage]
driver = "overlay"
runroot = "/dev/shm/$USER/runroot"
graphroot = "/dev/shm/$USER/root"

[storage.options.overlay]
mount_program = "/usr/bin/fuse-overlayfs-1.13"
```

### Building the image
Since it might take some time, we are going to build the image on a computing node. Ask an interactive reservation

```bash
srun --account <your-account> --pty bash
```

Once we got our allocation, we can move to the folder where we created the Dockerfile and run

```bash
podman build -t pytorch:25.01-py3 .
```