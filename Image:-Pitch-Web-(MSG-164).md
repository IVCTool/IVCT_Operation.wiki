# Image
`app-docker136.hex.tno.nl/pitch/web:2.3.0`

# Description
This image is the Pitch Web UI. The Web UI can be used to monitor and control CRCs, federations and federates.

# Synopsis

`docker run <docker options> pitch/web:2.3.0 <container options>`

# Docker options

`-p <port>:8080` : Web UI port. **Required**.

# Container options

None.

# Webview session information

`http://<host>:<port>/webview`

**Login**: Administrator

**Password**: admin

# Example
Replace in the Docker compose file below ``<YOUR MAC ADDRESS>`` by the MAC address associated with the license key in the license container. Start the composition and open in a webbrowser the page:`http://<host>:8080/webview`.

````
version: '3.2'

services:
 crc:
  image: app-docker136.hex.tno.nl/pitch/crc:5.4.0.0
  mac_address: <YOUR MAC ADDRESS>
  volumes:
  - type: volume
    source: license_volume
    target: /etc/.java/.systemPrefs/se/pitch/prti1516e/config
    read_only: true
    volume:
      nocopy: true

 license:
  image: my_license_container_image
  volumes:
  - license_volume:/license-key/

 web:
  image: app-docker136.hex.tno.nl/pitch/web:2.3.0
  ports:
  - "8080:8080"

volumes:
 license_volume:
````
