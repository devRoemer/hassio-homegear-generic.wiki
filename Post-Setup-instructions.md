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

## Disable auto device-permissions

Open `/config/homegear/main.conf` and change the value of `setDevicePermissions` to `false`. The homegear user is added to the group of `/dev/ttyUSB*` or a `/dev/ttyAMA*` devices automatically during startup. Leaving this flag enabled causes a warning in the log files. This is because Home Assistant auto mounts the devices to the docker container with homegear so that they are read only file systems.

## Disable node-blue

Node-Blue is a custom version of node-red that is integrated into homegear. If you want to configure workflows you should use the Home Assistant [Node-Rad addin](https://github.com/hassio-addons/addon-node-red) that offers better Home Assistant integration.

Open `/config/homegear/main.conf` and change the value of `enableNodeBlue` to `false`.

## Configuring your integration

Depending on your integration you have to configure different values. For further instruction have a look at the [Homegear](https://doc.homegear.eu/overview/) documentation.
