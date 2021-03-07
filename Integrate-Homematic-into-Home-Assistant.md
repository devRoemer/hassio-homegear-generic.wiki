To integrate homematic add the following section to your home assistant configuration

```
homematic:
  local_ip: 0.0.0.0
  local_port: 36845
  interfaces:
    wireless:
      host: xxxxxxxx-homegear
      port: 2001
      callback_ip: homeassistant
      callback_port: 36845
      resolvenames: json

```
Replace host with the hostname of the homegear docker container. (see Supervisor => Dashboard => Homegear => Information => Headline "Hostname")