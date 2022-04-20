The admin ui is available by calling the following url:

http://HASSIO-IP:2001/admin/

### Pre-Requirements
In "/config/homegear/rpcservers.conf" the section for port 2001 has to be changed.

Set webserver block to true (and consider following the recommendation in the comment above and disable the rpc server):
`webServer = true`

## Ingress support

Ingress support is not implemented at the moment. This is due to an [issue](https://github.com/Homegear/libhomegear-base/issues/8) in homegear.
It has already been fixed in the nightly build so that further testing will be possible in the near future.