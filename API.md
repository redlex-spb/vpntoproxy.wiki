### Create VPN connection/container
Request parameters:

| Parameter | Type | Required | Description |
| :---: | :---: | :---: | :---: |
| path | str | + | The absolute path to VPN configuration |
 
Example request:
```http request
POST /api/vpn HTTP/1.1
Host: <server address>:<port specified in the «server» configuration>
Content-Type: application/json

{
    "path": "/home/user/japan.ovpn"
}
```
Sample answer:
```json
{
  "status": true,
  "data": {
    "Id": "1cdba653864ff248047249fd4a092a388e3b30cffcdf673e2a50205cc99e8ccc",
    "Names": [
      "/ vpn_japan"
    ],
    "Image": "vpnwithproxy",
    "ImageID": "sha256: 752459abb49196e96c828731c87893e827059afd2301f08926961ec041aa25d1",
    "Command": "/usr/bin/openvpn.sh",
    "Created": 1617733068,
    "Ports": [
      {
        "IP": "0.0.0.0",
        "PrivatePort": 1080,
        "PublicPort": 9001,
        "Type": "tcp"
      }
    ],
    "Labels": {},
    "State": "running",
    "Status": "Up Less than a second (health: starting)",
    "HostConfig": {
      "NetworkMode": "default"
    },
    "NetworkSettings": {
      "Networks": {
        "bridge": {
          "IPAMConfig": null,
          "Links": null,
          "Aliases": null,
          "NetworkID": "77feae3e5712f2183fcced04bf2fbbd13a9920797dc8774f658ffee734bd8b81",
          "EndpointID": "f53804dbca4849381d4b96e6c5983249ef7843ea0cb31f2d465b6ff1687389b2",
          "Gateway": "172.17.0.1",
          "IPAddress": "172.17.0.2",
          "IPPrefixLen": 16,
          "IPv6Gateway": "",
          "GlobalIPv6Address": "",
          "GlobalIPv6PrefixLen": 0,
          "MacAddress": "02: 42: ac: 11: 00: 02",
          "DriverOpts": null
        }
      }
    },
    "Mounts": [
      {
        "Type": "volume",
        "Name": "7f81f54e84628b6253250cb2ee699f150b80c23dcaa00c399e606da9f14d4198",
        "Source": "",
        "Destination": "/ sys / fs / cgroup",
        "Driver": "local",
        "Mode": "",
        "RW": true,
        "Propagation": ""
      },
      {
        "Type": "volume",
        "Name": "17f371fdc4de2727980916c57ffd62e901fb62c3b9ed9d4b1f33c4c069796940",
        "Source": "",
        "Destination": "/ vpn",
        "Driver": "local",
        "Mode": "",
        "RW": true,
        "Propagation": ""
      },
      {
        "Type": "bind",
        "Source": "/home/user/japan.ovpn",
        "Destination": "/vpn/config.ovpn",
        "Mode": "",
        "RW": true,
        "Propagation": "rprivate"
      }
    ]
  }
}
```

### Get list of VPN connections/containers
Example request:
```http request
GET /api/vpn
Host: <server address>:<port specified in the «server» configuration>
```
Sample answer:
```json
{
  "status": true,
  "data": [
    {
      "Id": "1cdba653864ff248047249fd4a092a388e3b30cffcdf673e2a50205cc99e8ccc",
      "Names": [
        "/vpn_japan"
      ],
      "Image": "vpnwithproxy",
      "ImageID": "sha256:752459abb49196e96c828731c87893e827059afd2301f08926961ec041aa25d1",
      "Command": "/usr/bin/openvpn.sh",
      "Created": 1617733068,
      "Ports": [
        {
          "IP": "0.0.0.0",
          "PrivatePort": 1080,
          "PublicPort": 9001,
          "Type": "tcp"
        }
      ],
      "Labels": {},
      "State": "running",
      "Status": "Up 15 minutes (healthy)",
      "HostConfig": {
        "NetworkMode": "default"
      },
      "NetworkSettings": {
        "Networks": {
          "bridge": {
            "IPAMConfig": null,
            "Links": null,
            "Aliases": null,
            "NetworkID": "77feae3e5712f2183fcced04bf2fbbd13a9920797dc8774f658ffee734bd8b81",
            "EndpointID": "f53804dbca4849381d4b96e6c5983249ef7843ea0cb31f2d465b6ff1687389b2",
            "Gateway": "172.17.0.1",
            "IPAddress": "172.17.0.2",
            "IPPrefixLen": 16,
            "IPv6Gateway": "",
            "GlobalIPv6Address": "",
            "GlobalIPv6PrefixLen": 0,
            "MacAddress": "02:42:ac:11:00:02",
            "DriverOpts": null
          }
        }
      },
      "Mounts": [
        {
          "Type": "volume",
          "Name": "7f81f54e84628b6253250cb2ee699f150b80c23dcaa00c399e606da9f14d4198",
          "Source": "",
          "Destination": "/sys/fs/cgroup",
          "Driver": "local",
          "Mode": "",
          "RW": true,
          "Propagation": ""
        },
        {
          "Type": "volume",
          "Name": "17f371fdc4de2727980916c57ffd62e901fb62c3b9ed9d4b1f33c4c069796940",
          "Source": "",
          "Destination": "/vpn",
          "Driver": "local",
          "Mode": "",
          "RW": true,
          "Propagation": ""
        },
        {
          "Type": "bind",
          "Source": "/home/user/japan.ovpn",
          "Destination": "/vpn/config.ovpn",
          "Mode": "",
          "RW": true,
          "Propagation": "rprivate"
        }
      ]
    }
  ]
}
```

### Get connection/container information
Example request:
```http request
GET /api/vpn/1cdba653864ff248047249fd4a092a388e3b30cffcdf673e2a50205cc99e8ccc
Host: <server address>:<port specified in the «server» configuration>
```
Sample answer:
```json
{
  "status": true,
  "data": {
    "Id": "1cdba653864ff248047249fd4a092a388e3b30cffcdf673e2a50205cc99e8ccc",
    "Names": [
      "/vpn_japan"
    ],
    "Image": "vpnwithproxy",
    "ImageID": "sha256:752459abb49196e96c828731c87893e827059afd2301f08926961ec041aa25d1",
    "Command": "/usr/bin/openvpn.sh",
    "Created": 1617733068,
    "Ports": [
      {
        "IP": "0.0.0.0",
        "PrivatePort": 1080,
        "PublicPort": 9001,
        "Type": "tcp"
      }
    ],
    "Labels": {},
    "State": "running",
    "Status": "Up 18 minutes (healthy)",
    "HostConfig": {
      "NetworkMode": "default"
    },
    "NetworkSettings": {
      "Networks": {
        "bridge": {
          "IPAMConfig": null,
          "Links": null,
          "Aliases": null,
          "NetworkID": "77feae3e5712f2183fcced04bf2fbbd13a9920797dc8774f658ffee734bd8b81",
          "EndpointID": "f53804dbca4849381d4b96e6c5983249ef7843ea0cb31f2d465b6ff1687389b2",
          "Gateway": "172.17.0.1",
          "IPAddress": "172.17.0.2",
          "IPPrefixLen": 16,
          "IPv6Gateway": "",
          "GlobalIPv6Address": "",
          "GlobalIPv6PrefixLen": 0,
          "MacAddress": "02:42:ac:11:00:02",
          "DriverOpts": null
        }
      }
    },
    "Mounts": [
      {
        "Type": "volume",
        "Name": "7f81f54e84628b6253250cb2ee699f150b80c23dcaa00c399e606da9f14d4198",
        "Source": "",
        "Destination": "/sys/fs/cgroup",
        "Driver": "local",
        "Mode": "",
        "RW": true,
        "Propagation": ""
      },
      {
        "Type": "volume",
        "Name": "17f371fdc4de2727980916c57ffd62e901fb62c3b9ed9d4b1f33c4c069796940",
        "Source": "",
        "Destination": "/vpn",
        "Driver": "local",
        "Mode": "",
        "RW": true,
        "Propagation": ""
      },
      {
        "Type": "bind",
        "Source": "/c/Users/Администратор/go/src/vpntoproxy/deployments/docker-vpnwithproxy/vpn/japan.ovpn",
        "Destination": "/vpn/config.ovpn",
        "Mode": "",
        "RW": true,
        "Propagation": "rprivate"
      }
    ]
  }
}
```

### Check the functionality of the VPN

Request parameters:

| Parameter | Type | Required | Description |
| :---: | :---: | :---: | :---: |
| id| str | + | connection/container id |

Example request:
```http request
GET /api/vpn/checkVpn?id=1cdba653864ff248047249fd4a092a388e3b30cffcdf673e2a50205cc99e8ccc
Host: <server address>:<port specified in the «server» configuration>
```
Sample answer:
```json
{
  "status": true,
  "data": null
}
```

### Check the functionality of the proxy

Request parameters:

| Parameter | Type | Required | Description |
| :---: | :---: | :---: | :---: |
| id| str | + | connection/container id |

Example request:
```http request
GET /api/vpn/checkProxy?id=1cdba653864ff248047249fd4a092a388e3b30cffcdf673e2a50205cc99e8ccc
Host: <server address>:<port specified in the «server» configuration>
```
Sample answer:
```json
{
  "status": true,
  "data": null
}
```

### Close the connection/container
Example request:
```http request
DELETE /api/vpn/1cdba653864ff248047249fd4a092a388e3b30cffcdf673e2a50205cc99e8ccc
Host: <server address>:<port specified in the «server» configuration>
```
Sample answer:
```json
{
  "status": true,
  "data": null
}
```