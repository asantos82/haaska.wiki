# Architecture Overview

With Haaska and SSH tunnel we will only need to expose the ssh port to the Internet. There is no need to expose port 433, and to create certificates for it.

## SSH server and HomeAssintant colocated

```console
+---------------------+           |      +---------------------------+
|         AWS         |           |      |   LOCAL SERVER            |
|                     |           |      |                           |
|                     |           |      |                           |
|                     | ==== SSH ==== >  |:22 SSH                    |
|    HAASKA LAMBDA    |           |      |                           |
|                     |           |      |      :8123 HOMEASSISTANT  |
|                     |           |      |                           |
+---------------------+           |      +---------------------------+
                               FIREWALL - ONLY PORT 22 OPEN
```

In the architecture above the local ssh server and homeassistant are running on the same host. The ports for ssh, and HA shown are the defaults. You can run ssh, and HA in any port you want.

The flow from alexa to your local HA instance goes via the following steps.

- Alexa call the haaska lambda functions
- Haask lambda function connects via ssh to our local server
- After ssh is established, haask tunnels HA API REST request towards the HA service

## SSH server and HomeAssintant running of different hosts

```console
+---------------------+           |      +------------------+                  +---------------------------+
|         AWS         |           |      |   LOCAL SERVER   |                  |    ANOTHER LOCAL SERVER   |
|                     |           |      |                  |                  |                           |
|                     |           |      |                  |                  |                           |
|                     | ==== SSH ==== >  |:22 SSH           |<== LOCAL NET ==> |    :8123 HOMEASSISTANT    |
|    HAASKA LAMBDA    |           |      |                  |                  |                           |
|                     |           |      |                  |                  |                           |
|                     |           |      |                  |                  |                           |
+---------------------+           |      +------------------+                  +---------------------------+
                               FIREWALL - ONLY PORT 22 OPEN
```

In the architecture above the local ssh server and homeassistant are running on different hosts, but on the same network. The ports for ssh, and HA shown are the defaults. You can run ssh, and HA in any port you want.

The flow from alexa to your local HA instance goes via the following steps.

- Alexa call the haaska lambda functions
- Haask lambda function connects via ssh to our local server
- After ssh is established, haask tunnels HA API REST request towards the local server
- The local server is able to deliver the API REST request to HA running on the other local server
