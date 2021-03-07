## Disable unused RpcServers

Open `/config/homegear/rpcservers.conf` and comment out all RPCServers (and the corresponding configuration flags) you don't need/use.
As an example i am only using the max integration and commented out everything except RPCServer1 that is also used for the web ui.

Even if you need more it is recommended to start with a small setup and configure others if the rest works. Keep an eye on the log files!

