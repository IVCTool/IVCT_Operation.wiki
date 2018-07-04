# Image
`app-docker136.hex.tno.nl/pitch/crc:5.4.0.0`
# Description
This image is the Pitch CRC (Central RTI Component).
# Synopsis
`docker run <docker options> pitch/crc:<tag> <container options>`

# Docker options
`--mac-address=00:18:8B:0D:4F:0B` : MAC address for license purposes. **Required**.

`-v <my settings file>:/root/prti1516e/prti1516eCRC.settings` : use the given settings file as base rather than the default settings file. Optional.

`-e CRC_NICKNAME=<crc name>` : Use this as the nickname for the CRC. Default is `crc-<container hostname>`. Optional

`-e CRC_PORT=<crc port>` : Use this CRC port number. Default is `8989`. Optional.

`-e CRC_SKIP_CONNECTIVITY_CHECK=<boolean>` : Skip connectivity test back to connecting LRC. Default is `false`. Optional.

`-e CRC_REJECT_MISMATCHED_VERSIONS=<boolean>` : Reject LRCs with miss-matching version. Default is `true`. Optional.

`-e CRC_BOOSTERADDRESS=<BoosterHost>:<BoosterPort>` : Start in Booster Mode, using the given booster host address and port number. Default is Direct Mode. Optional.

`-e DISPLAY=<XServerHost>:<DisplayNumber>` : if set, use this X display as GUI. For example `xserver:0`. Optional.

If `CRC_BOOSTERADDRESS` and/or `DISPLAY` is set then the container will wait for the ``XServerHost`` and/or ``BoosterHost`` to start.

# Container options
`-h` : Display help information.

`-l <key>` : run license activator with the given key.

`-i` : Set interactive mode. This option should be used in combination with the docker option `-i` in order to use the container TTY. Default is non-interactive.

# Example
## Run CRC with license container 

This example demonstrates how to run the Pitch CRC with a license container.

The steps are:

1. Create a ``.env`` file for the definition of required environment variables
2. Create a ``docker-compose`` file
3. Start the composition
4. Open the XServer web page to view the Pitch CRC UI

### Step 1: Create ``.env`` file

Create a ``.env`` file with the following content:

````
MAC_ADDRESS=00:18:8B:0D:4F:0B
````

The MAC address value is an example. You must replace this value by the MAC address value that is associated with your Pitch CRC license.

### Step 2: Create ``docker-compose`` file

Create a ``docker-compose.yml`` file with the following content:

````
version: '3.2'

services:
 crc:
  image: app-docker136.hex.tno.nl/pitch/crc:5.4.0.0
  mac_address: ${MAC_ADDRESS}
  environment:
  - DISPLAY=xserver:0
  volumes:
  - license_volume:/etc/.java/.systemPrefs/se/pitch/prti1516e/config:nocopy

 license:
  image: my_license_container_image
  volumes:
  - license_volume:/license-key

 xserver:
  image: app-docker136.hex.tno.nl/library/xserver
  ports:
  - "8080:8080"

volumes:
 license_volume:
````

This composition defines a ``crc`` service, a ``license`` service and a ``xserver`` service. The ``license`` container image holds the license key for the ``crc`` . The key is copied into the ``license_volume`` and mounted from the CRC container. The ``xserver`` is used to display the CRC UI.

### Step 3: Start the composition

Start the composition with the command ``docker-compose up``.

As you can see in the console output, the license container exits once the data is copied to the named volume ``license_volume``on the Docker host. This volume is mounted from the CRC container.

### Step 4: Open the XServer web page

Open the web page ``http://<host>:8080/vnc_auto.html`` to access the CRC UI, replacing ``<host>`` by your Docker host address. Click the License button to check the number of licenses.