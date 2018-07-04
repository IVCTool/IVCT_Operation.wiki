# Image

`app-docker136.hex.tno.nl/pitch/lrc:5.4.0.0-<platform>`

`app-docker136.hex.tno.nl/portico/lrc:nightly-20160528-<platform>`

* platform for Pitch: alpine, debian, centos6, centos7
* platform for Portico: alpine, debian

# Description
These images are LRC base images for HLA federate applications. An HLA federate application is the federate code without any RTI libraries. The LRC base images are based on Alpine Linux, Debian or CentOs, and include a Java JRE (version 8). Currently supported RTIs: Pitch, Portico, MaK.

Two approaches - design patterns - for the containerization of HLA federate applications using an LRC base image are described in SISO SIW paper [2016-SIW-031](https://www.sisostds.org/DigitalLibrary.aspx?Command=Core_Download&EntryId=44931), available from the SISO Digital Library. The patterns are named:
* Containerization via extension
* Containerization via composition

Please read the SIW paper to learn more.

## LRC settings
LRC settings are environment variables used to configure the LRC. There are general environment variables applicable to any RTI, and RTI specific variables.

### General
| LRC version | Environment variable  | Description                                                  | Default if not specified |
| ----------- | --------------------- | ------------------------------------------------------------ | ------------------------ |
|             | ``LRC_ENTRYPOINT``    | Shell script to start the federate application               | Container exit           |
|             | ``LRC_MASTERADDRESS`` | Master hostname and port number as ``<name>:<port>``         | (i)                      |
|             | ``LRC_MINSLEEP``      | Minimum sleep time in integer seconds before the LRC base image starts the federate application | `0`                      |
|             | ``LRC_MAXSLEEP``      | Maximum sleep time in integer seconds before the LRC base image starts the federate application | `$LRC_MINSLEEP`          |

(i) dependent on LRC base image:
* Pitch: if LRC_MASTERADDRESS is unset or empty string then defaults to $PITCH_CRCADDRESS
* Portico: unset for Portico

If ``LRC_MASTERADDRESS`` is set to a non-empty string (that is not equal to the zero IP address - 0.0.0.0), then the LRC base image attempts to connect to the master address before starting the federate application. The design pattern is that a master component bootstraps on the master host, creates/joins the federation execution, and opens the master port when ready. Once the port is open, an LRC base image can then start the federate application. For a Pitch LRC base image the Pitch CRC is by default the master component; this can be changed by providing other values for master host/port.

The MIN-MAX sleep period applies from the point in time where the master host/port is open (if master host/port set), or from the point in time where the container is started (if master host/port unset).

### Pitch
| LRC version | Environment variable                | Description                                                  | Default if not specified                     |
| ----------- | ----------------------------------- | ------------------------------------------------------------ | -------------------------------------------- |
|             | ``PITCH_CRCADDRESS``                | CRC address in the format of `<host>:<port>` or `<crc-nickname>@<boost host>:<boost port>` | ``crc:8989``                                 |
|             | ``PITCH_BOOSTADAPTER``              | The network adapter that the LRC should use for the Booster network. | Use IP route to booster to determine adapter |
|             | ``PITCH_ADVERTISE_ADDRESS``         | Use this address to advertise the LRC. The format is ``[<host address>][:[<mintcpport>]-[<maxtcpport>][:[<minudpport>]-[<maxudpport>]]]`` | Mode IP, ``:6000-6999:5000-5999``            |
|             | ``PITCH_BOOSTER_ADVERTISE_ADDRESS`` | Use this address to advertise the LRC to Booster. The format is ``[<host address>][:[<mintcpport>]-[<maxtcpport>][:[<minudpport>]-[<maxudpport>]]]`` | Mode Auto, ``:6000-6999:5000-5999``          |
|             | ``PITCH_LRCADAPTER``                | The network adapter that the LRC should use.                 | Use IP route to CRC to determine adapter     |
|             | ``PITCH_ENABLETRACE``               | Set to any value to enable. Enable RTI and Federate Ambassador tracing to console. | No tracing                                   |

When using ``PITCH_ADVERTISE_ADDRESS`` with a port range, make sure that the same port range is also provided in the container ``-p`` option. For example:

````
docker run \
	-e PITCH_ADVERTISE_ADDRESS=10.10.10.11:6100-6110 \
	-p 6100-6110:6100-6110 \
	app-docker136.hex.tno.nl/imagename
````

### Portico
| LRC version | Environment variable            | Description                                                  | Default if not specified |
| ----------- | ------------------------------- | ------------------------------------------------------------ | ------------------------ |
|             | ``PORTICO_RTI_RID_FILE``        | File path to the Portico RID file                            | $LRC_HOME/RTI.rid        |
|             | ``PORTICO_LOGLEVEL``            | Specify the level that Portico will log at. Valid values are: TRACE, DEBUG, INFO, WARN, ERROR, FATAL, OFF. | Current setting (WARN)   |
|             | ``PORTICO_UNIQUEFEDERATENAMES`` | Ensure that all federates in a federation have unique names. When false, Portico will change the requested name from "name" to "name (handle)" thus making it Unique. Valid values are: true, false. | Current setting (true)   |
|             | ``PORTICO_LRCADAPTER``          | The network adapter (network interface) that the LRC should use. The name must be an exact match. | Whatever JGroups selects |

### MÄK RTI

| LRC version | Environment variable   | Description                                                  | Default if not specified                                  |
| ----------- | ---------------------- | ------------------------------------------------------------ | --------------------------------------------------------- |
|             | `MAK_RTI_RID_FILE`     | The path to a custom RID file. Note that such a custom file needs to conform to certain RID properties used by the `rtiexec`. Two RID files are supplied in the `mak-rti-base` image at `/etc/makrti/rid.mtl` and `/etc/makrti/rid-lm.mtl`. See [MÄK rtiexec Image](MÄK-rtiexec-Image) for more details. | `/etc/makrti/rid.mtl` as set by the `mak-rti-base` image. |
|             | `MAK_RTIEXEC_ADDR`     | The IP address of the endpoint supplying the `rtiexec` (or, more accurately, the IP address of an RTI forwarder, which, by default, runs with the `rtiexec`). | Not set. See environment variable `MAK_RTIEXEC_HOSTNAME`. |
|             | `MAK_RTIEXEC_HOSTNAME` | The hostname (container name) of the endpoint running the `rtiexec` (see `MAK_RTIEXEC_ADDR`). If `MAK_RTIEXEC_ADDR` is not set, the IP address of the endpoint running the `rtiexec` will be looked up within `/etc/hosts` using the value of the `MAK_RTIEXEC_HOSTNAME` environment variable. It is necessary to start a container using `ma-lrc-base` with a `link` option so that an entry is written into `/etc/hosts`. The IP address is written into the RID file (located via environment variable `RTI_RID_FILE`) for parameter `RTI_tcpForwarderAddr`. | `rtiexec`                                                 |
|             | `MAK_LOG_LEVEL`        | Change the level of logging detail generated by the LRC. Values in the range 0--4 are valid with 0 being no logging and 4 being the most detailed | 2                                                         |
|             | `MAK_LOGFILE_DIR`      | Specify a directory into which LRC log files will be written. This is most useful if it is a volume mount so that the log file becomes visible on the host system | Working directory of the federate                         |
|             | `MAK_FEDERATE_LOGFILE` | The name of the log file to be written by the LRC. The file is written into `MAK_LOGFILE_DIR`. Logging to file is not enabled unless this environment variable is set. | Not set                                                   |

### Java federate
For a Java federate `LRC_CLASSPATH` must be added to the Java `CLASSPATH` environment variable or to the java -cp command line option. In addition, for the MÄK LRC, the contents of `LRC_LIBRARYPATH` must be added to the `LD_LIBRARY_PATH` environment variable. This is required as the MÄK RTI implementation of the Java HLA Interface Specification is a binding layer over a C++ implementation and those C++ libraries need to be on the `LD_LIBRARY_PATH` at runtime.

###  C++ federate
For a C++ federate `LRC_LIBRARYPATH` must be added to the `LD_LIBRARY_PATH` environment variable.

## Federate application settings
Federate settings are environment variables to use by or to initialize the federate application.

| LRC version | Environment variable | Description                                                  |
| ----------- | -------------------- | ------------------------------------------------------------ |
|             | ``FEDERATIONNAME``   | The federate shall use this name as the name of the federation to join. This variable is by default set to “TheWorld”. The setting can be overridden by the user by setting the variable to some value. |
|             | ``LRC_HOME``         | Home directory in which the LRC include files and libraries are stored. |
|             | ``LRC_CLASSPATH``    | RTI class path files for Java applications.                  |
|             | ``LRC_LIBRARYPATH``  | RTI library search path for shared objects for C++ applications. |
|             | ``JAVA_HOME``        | Installation directory of the Java Runtime Environment.      |
|             | ``LRC_VERSION``      | Version identification of the LRC image.                     |

# Other information
## Containerization via extension
Linking by extension takes the traditional approach of building a federate application image based on an LRC image. In this pattern, the container image of the federate application is built using the Dockerfile FROM instruction. The FROM instruction sets the base image for the federate application, in this case an LRC image. The LRC is combined with the federate application at image build time. As an example, consider building a federate application image based on msaas/pi-lrc-base:5.3.0.0-alpine, a small image based on Alpine Linux, with Pitch LRC version 5.3.0.0 and Java Runtime Engine 8 installed. The Dockerfile for building the federate application image looks as follows:

```
FROM app-docker136.hex.tno.nl/pitch/lrc:5.4.0.0-alpine

#Install application
COPY ./application /root/application

#Set entrypoint
ENV ENTRYPOINT=/root/application/start.sh
```

This Dockerfile does the following three things:
* It sets the base image to ``pitch/lrc:5.4.0.0-alpine``
* It copies the application directory, containing the federate application, to the filesystem of the container at /root/application
* It defines the environment variable ENTRYPOINT, setting it to the name of a shell script that is used to
  start the federate application (in this example start.sh)

The installation directory can be anywhere in the container’s filesystem, so long as the ENTRYPOINT environment variable points to a shell script that starts the federate application.

The start script is federate application specific and will receive all the container command line options (if any)
from the callee (the launch.sh script in the base LRC image). For a Java federate application, the start script may be as follows:

```
#!/bin/sh
java -cp MyApplication.jar:$LRC_CLASSPATH myapplication.Main $@
```

The environment variable LRC_CLASSPATH is set by the base LRC image and has all the necessary LRC jar files for interacting with the RTI (equivalent environment variables would be set in the LRC base image for sourcing C++ shared object libraries). The command line options are passed on to the federate application via “$@”.

## Gracefully stopping a containerized HLA federate application
When a container is stopped (with the docker stop command) the signal SIGTERM is sent to the process with PID 1 running inside the container. If this process does not terminate within 10 seconds, Docker will kill the process with the signal SIGKILL. This means that an HLA federate application will "disappear" abruptly from the federation execution and any resouces that the container process holds are not released in an orderly fashion. Thus to gracefully stop a container and its containing process(es), the process with PID 1 must handle the SIGTERM signal.

As mentioned earlier the federate application is started through the shell script defined by the environment variable ENTRYPOINT. The LRC launch.sh script ensures that this shell script runs in a shell with PID 1.

When the start script listed in the previous section is used to start the application, the application will not be terminated by the SIGTERM. This is because the application is actually executed in a new shell, forked from the shell with PID 1. The new shell will not receive the SIGTERM signal.

For a Java federate application, the following start script can be used to forard the SIGTERM signal to the application, running inside a Java Virtual Machine (JVM):

```
#!/bin/sh

# Initialise the PID of the application
pid=0

# define the SIGTERM-handler
term_handler() {
  echo 'Handler called'
  if [ $pid -ne 0 ]; then
    kill -SIGTERM "$pid"
    wait "$pid"
  fi
  exit 143; # 128 + 15 -- SIGTERM
}

# on signal execute the specified handler
trap 'term_handler' SIGTERM

# run application in the background and set the PID
java -cp MyApplication.jar:$LRC_CLASSPATH myapplication.Main $@ &
pid="$!"

wait "$pid"
```

The start script forwards the SIGTERM to the JVM, where it is up to the application running inside the JVM to handle the SIGTERM. The application running inside the JVM should use a _Shutdown Hook_ to catch the shutdown of the JVM. For more information on handling SIGTERM and JVM shutdown, see [Shutdown Hook](https://docs.oracle.com/javase/7/docs/api/java/lang/Runtime.html).