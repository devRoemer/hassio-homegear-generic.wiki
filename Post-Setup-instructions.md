## Disable unused RpcServers

Open `/config/homegear/rpcservers.conf` and comment out all RPCServers (and the corresponding configuration flags) you don't need/use.
As an example i am only using the max integration and commented out everything except RPCServer1 that is also used for the web ui.

Even if you need more it is recommended to start with a small setup and configure others if the rest works. Keep an eye on the log files!

## Disable unused device families

The device family configurations are stored in `/config/homegear/families`

By default after a regular homegear installation these are enabled:
* beckhoff
* EnOcean
* HomeMatic BidCoS 
* homematicwired
* INSTEON
* Intertechno
* ipcam
* knx
* kodi
* max
* m-bus
* miscellaneous
* rs2w
* rsl
* sonos
* zigbee
* z-wave

It is recommended to disable the ones you don't need. Threfore open the corresponding configuration and have a look at the section `[General]`. Disable the module by setting the flag `moduleEnabled` to `false`

## Configuring your integration

Depending on your integration you have to configure different values. For further instruction have a look at the [Homegear](https://doc.homegear.eu/overview/) documentation.

## Using serial/usb devices

If you need an external usb/serial device of the host it is already automounted to the homegear container. If you want to use a `/dev/ttyUSB*` or a `/dev/ttyAMA*` device the homegear user has already the required access permission to the group of this device.

To get the required device path just open the Hassio web interface and click on Supervisor => System => ... in the Host section => Hardware.

The result there looks like this:
```
 - name: ttyUSB0
    sysfs: >-
      /sys/devices/platform/scb/fd500000.pcie/pci0000:00/0000:00:00.0/0000:01:00.0/usb1/1-1/1-1.3/1-1.3:1.0/ttyUSB0/tty/ttyUSB0
    dev_path: /dev/ttyUSB0
    subsystem: tty
    by_id: /dev/serial/by-id/usb-1a86_USB2.0-Serial-if00-port0
```
Don't use the value of `dev_path`. This could change on every reboot. Instead better use the value of `by_id` for the homegear config.
