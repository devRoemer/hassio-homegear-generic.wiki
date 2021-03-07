## The config directory
This directory contains the main configuartion of homegear and all the devices.

A folder named `homegear/` will be added to the `/config` directory of your Hassio installation.
(`/config` is where all your other Home Assistant config files live as well)

`/config/homegear` corresponds to `/etc/homegear` in Homegear.

## The shared data directory
Homegear usually stores its database (`/share/homegear/lib/db.sql`) and other variable data in this directory.

**It is advisable to perform backups of this folder!**

A folder named `homegear/` will be added to the `/share` directory of your Hassio instance.

`/share/homegear/lib` is mapped to `/var/lib/homegear` in the Docker container.

## Accessing the logs

Homegear logs will be in `/share/homegear/log`