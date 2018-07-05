# Create a Pitch license container

The Pitch RTI requires a license key in order to run. The license file with the license key and the associated MAC address must be requested from Pitch.

The steps below describe how to create a Pitch license container with the license key in it, and how to run the Pitch RTI with the Pitch license container. The creation of the license container image only has to be done once.

## Run license activator

From a Linux shell execute the following command:

```
sed -n 2p LicenseFile.txt
```

This command outputs a value, i.e. the second line in the license file.

Next, run the license activator to create a license key file from this value, using the following command from a Linux shell:

```
docker run \
  --mac-address=<YOUR MAC ADDRESS> \
  --rm -v /tmp/config:/etc/.java/.systemPrefs/se/pitch/prti1516e/config \
  app-docker136.hex.tno.nl/pitch/la primary '<VALUE>'
```

Where `<YOUR MAC ADDRESS>` must be replaced by the MAC address provided by Pitch, and `<VALUE>` by the output of the command ran earlier.

After running this command a file `prefs.xml` should be created in the directory `/tmp/config`on the host filesystem.

## Create license container image

In this step a license container image is built with the license key file in it. We use `docker-compose` to create the license container image, so make sure `docker-compose` is installed (see https://docs.docker.com/compose/install).

First create a directory named `builddir` with the following files in it:

```
docker-compose.yml
Dockerfile
prefs.xml
```

Where the content of the `docker-compose.yml` file is:

```
version: '2'

services:
 license:
  build:
   context: .
   dockerfile: Dockerfile
  image: my_license_container_image
```

The content of the `Dockerfile` is:

```
FROM tianon/true
COPY ./prefs.xml /license-key/
```

And where the file `prefs.xml` is copied from `/tmp/config`.

Next, create the license container image with the following command executed from the `builddir`:

```
bergtwvd@app-docker00:~/tmp$ cd builddir
bergtwvd@app-docker00:~/tmp/builddir$ docker-compose build
Building license
Step 1/2 : FROM tianon/true
 ---> 191a8fe8c333
Step 2/2 : COPY ./prefs.xml /license-key/
 ---> 891729b903e0
Removing intermediate container 4a4407c41441
Successfully built 891729b903e0
Successfully tagged my_license_container_image:latest
```

The result is a tiny license container image of about 400 bytes:

```
bergtwvd@app-docker00:~/tmp/builddir$ docker images | grep my_license_container_image
my_license_container_image                                           latest                      891729b903e0        52 seconds ago      398B
```

## Run the Pitch RTI with a license container

In this final step we show how to run the Pitch RTI with a license container. Again, we use `docker-compose` to start the containers.

First create the directory `rundir` with the following ``docker-compose.yml`` file in it, where you need to replace `<YOUR MAC ADDRESS>` by the MAC address used in the first step above:

```
version: '3.2'

services:
 crc:
  image: app-docker136.hex.tno.nl/pitch/crc:5.3.2.1
  mac_address: <YOUR MAC ADDRESS>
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
```

Go into the `rundir` and start the composition. Something like the following output should appear:

```
bergtwvd@app-docker00:~/tmp$ cd rundir
bergtwvd@app-docker00:~/tmp/rundir$ docker-compose up
Creating network "rundir_default" with the default driver
Creating volume "rundir_license_volume" with default driver
Creating rundir_license_1 ... done
Creating rundir_xserver_1 ... done
Creating rundir_crc_1     ... done
Attaching to rundir_xserver_1, rundir_license_1, rundir_crc_1
xserver_1  | 2018-04-16 20:07:18,243 CRIT Supervisor running as root (no user in config file)
xserver_1  | 2018-04-16 20:07:18,265 CRIT Server 'inet_http_server' running without any HTTP authentication checking
xserver_1  | 2018-04-16 20:07:18,265 INFO supervisord started with pid 1
crc_1      | CRC: CRC_NICKNAME=crc-99b031ca099d
crc_1      | CRC: CRC_PORT=8989
crc_1      | CRC: CRC_SKIP_CONNECTIVITY_CHECK=false
crc_1      | CRC: CRC_REJECT_MISMATCHED_VERSIONS=true
crc_1      | CRC: CRC_BOOSTERADDRESS=
crc_1      | CRC: DISPLAY=xserver:0
crc_1      | CRC: Wait for XServer at xserver:6000
rundir_license_1 exited with code 0
xserver_1  | 2018-04-16 20:07:19,267 INFO spawned: 'X11' with pid 10
xserver_1  | 2018-04-16 20:07:19,269 INFO spawned: 'novnc' with pid 11
xserver_1  | 2018-04-16 20:07:19,270 INFO spawned: 'x11vnc' with pid 12
xserver_1  | 2018-04-16 20:07:19,271 INFO spawned: 'fluxbox' with pid 13
crc_1      | CRC: Wait for XServer at xserver:6000
xserver_1  | 2018-04-16 20:07:20,292 INFO success: X11 entered RUNNING state, process has stayed up for > than 1 seconds (startsecs)
xserver_1  | 2018-04-16 20:07:20,292 INFO success: novnc entered RUNNING state, process has stayed up for > than 1 seconds (startsecs)
xserver_1  | 2018-04-16 20:07:20,292 INFO success: x11vnc entered RUNNING state, process has stayed up for > than 1 seconds (startsecs)
xserver_1  | 2018-04-16 20:07:20,292 INFO success: fluxbox entered RUNNING state, process has stayed up for > than 1 seconds (startsecs)
crc_1      | CRC: XServer xserver:6000 is up
crc_1      | CRC: start
crc_1      | ===================
crc_1      | run non-interactive
crc_1      | ===================
crc_1      |
crc_1      | RTIexec for Pitch pRTI(tm) v5.3.2.1  build 2699 for IEEE 1516-2010
crc_1      | Copyright (c) 2015 Pitch Technologies AB, http://www.pitch.se
crc_1      |
crc_1      | Type HELP for help
```

Note that the license container correctly exited with zero status. The data from the license container image has been copied to the host filesystem as a docker volume, from where it is mounted by the crc container.

To check if the license key is active, open a webbrowser and navigate to `http://<HOST ADDRESS>:8080/vnc_auto.html` , replacing `<HOST ADDRESS>` by the address of your Docker host. Click on the License button and the correct number of licenses should be shown.

In case the license container is updated with new license data, the license key data needs to be removed from the host filesystem so that the new data can be copied to the host filesystem. To remove the license key data from the host filesystem, make sure no container that mounts the data is running. Issue the command `docker volume prune` to remove the data.