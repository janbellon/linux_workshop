# Linux Workshop
A linux image creation workshop for PXE boot.

## Building Debian 13 Live
To build the live debian 13 image, we will use the `live-build` tool
```bash
cd debian-13
```
### Launching the lb container and building the image
```bash
sudo podman run -it --volume .:/root --rm debian:13 bash
```
Install live-build
```bash
apt update && apt install live-build -y
```
Create the configuration
```bash
lb config
```
Launch the build
```bash
rm build.log && lb build 2>&1 | tee build.log
```

The generated files are located in the `binary/` directory.

Before launching a new build, clean the old one
```bash
lb clean --purge
```
