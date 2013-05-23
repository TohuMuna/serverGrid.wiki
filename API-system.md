# Creating your own ServerGrid "server app"

## Inserting your information

If you do not want to use the PHP script (or are unable to use it) you can create your own status file which posts your data to the ServerGrid API.

API Location:
url : http://_locationofyourserver_/api/updateMyGrid/

Method: **POST**

### Required Post variables:
* myIdent : your 32-character unique server identifier
* serverid : your server id in the monitoring app
* userid : your user id in the ServerGrid monitoring app
* memfree : free memory in Unix format   **MemFree:          120248 kB**
* hostname : your system hostname
* version : your kernel version
* uptime : your uptime in seconds
* loadavg : your load average in Unix format **0.00 0.01 0.05 1/172 6805**

The Ident, serverid and userid can be obtained from the Get Scripts page on the monitoring application. These are provided in the PHP code.