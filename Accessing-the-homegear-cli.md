You might wish to configure your integration by using shell commands. Below you can find one way to access the cli of your homegear instance. There are various other procedures to achieve the same, but this is one of the easiest ways to do so.

## Preconditions
* On hassio install the addon to have ssh access over a web terminal: https://github.com/hassio-addons/addon-ssh
* Protected mode is (temporary) disabled in the addon
* For security reasons you can manually start the addon if you need access and leave it stopped otherwise

## How to access cli
* Click on the Terminal icon in the menu (that appears after installing and starting the addon mentioned above)
* Call "docker ps -a"
* Note the first 4 digits of the container id of the image "devroemer/hassio-homegear-generic-<arch>:<version>"
* Call "docker exec -it <first4DigitsOfDockerId> /bin/bash"
* You are now inside the container where you can use the cli by calling "homegear -r"
* Press "CTL + C" and type "exit" to leave the container again

Here you can find the documentation of the cli: https://doc.homegear.eu/homegear/cli.html