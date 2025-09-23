# Ubuntu

The following instructions are to flash your SD card with the desired OS and configuration specified in the cloud-init config [file](./cloud-config.yml).

> See https://cloudinit.readthedocs.io/en/stable/ for more details.

## Downloads the Flash tool

```bash
sudo curl -L "https://github.com/hypriot/flash/releases/download/2.7.2/flash" -o /usr/local/bin/flash
sudo chmod +x /usr/local/bin/flash
```

## Download and extract the image

```bash
curl -kL "https://cdimage.ubuntu.com/releases/noble/release/ubuntu-24.04.3-preinstalled-server-arm64+raspi.img.xz" -o ~/Downloads/ubuntu-24.04.3-preinstalled-server-arm64+raspi.img.xz
unxz -T 0 ~/Downloads/ubuntu-24.04.3-preinstalled-server-arm64+raspi.img.xz
```

## Flash

```bash
flash \
    --userdata setup/cloud-config.yml \
    ~/Downloads/ubuntu-24.04.3-preinstalled-server-arm64+raspi.img
```

## Boot

Place the SD Card in your RPi and give the system approx ~10 minutes to boot before trying to SSH.
