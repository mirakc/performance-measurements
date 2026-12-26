# Performance measurements of tuner servers

The performance metrics described in
[this page](https://github.com/mirakc/mirakc#6-ts-streams-at-the-same-time) were
collected by using the following command executed on a local PC:

```console
$ sh measure.sh http://${TARGET}:40772 10m >/dev/null
Reading TS packets from mx...
Reading TS packets from etv...
Reading TS packets from nhk...
Reading TS packets from nkk-bs...
Reading TS packets from bs11...
Reading TS packets from ouj...
CHANNEL  #BYTES      #PACKETS  #DROPS
-------  ----------  --------  ------
mx       870531072   4630484   0
etv      1184284672  6299386   0
nhk      1076969472  5728561   0
nkk-bs   1254539264  6673081   0
bs11     1400160256  7447660   0
ouj      456212480   2426662   0

NAME    BASE  MIN   MAX   MIN+  MAX+
------  ----  ----  ----  ----  ----
cpu     1     17    19    16    18
memory  343   359   373   16    30
load1   0     0.24  1.22  0.24  1.22
tx      0     84    93    84    93
rx      0     118   119   118   119

http://localhost:9090/graph?<query parameters for showing metrics>
```

## Results

mirakc/3.4.98 (Alpine):

```
NAME    BASE  MIN   MAX   MIN+  MAX+
------  ----  ----  ----  ----  ----
cpu     1     17    19    16    18
memory  343   359   373   16    30
load1   0     0.24  1.22  0.24  1.22
tx      0     84    93    84    93
rx      0     118   119   118   119
```

mirakc/3.4.98 (Debian):

```
NAME    BASE  MIN   MAX   MIN+  MAX+
------  ----  ----  ----  ----  ----
cpu     1     17    20    16    19
memory  349   367   374   18    25
load1   0     0.51  1.08  0.51  1.08
tx      0     96    103   96    103
rx      0     118   119   118   119
```

Mirakurun/4.3.0

```
NAME    BASE  MIN   MAX   MIN+  MAX+
------  ----  ----  ----  ----  ----
cpu     1     20    25    19    24
memory  402   510   562   108   160
load1   0     0.44  1.21  0.44  1.21
tx      0     87    105   87    105
rx      0     118   119   118   119
```

## Environment

Target Server:

* Raspberry Pi 4B (ARM Cortex-A72, DRAM: 8GB)
  * [Raspberry Pi OS (64-bit)] Lite
  * Linux Kernel: 6.18.65
  * Make sure that `cgroup_memory=1 cgroup_enable=memory` is specified in
    `cmdline.txt`
    * See https://github.com/raspberrypi/Raspberry-Pi-OS-64bit/issues/124
* Receive TS packets from the upstream server by using `curl`
* `cat` is used as a decoder
* `MALLOC_ARENA_MAX=2`

Upstream Server:

* Mini PC (Intel Celeron N5105, DRAM: 8GB)
  * Arch Linux
  * Linux Kernel: 7.3.11
* mirakc/mirakc:main-alpine
* PLEX PX-Q3U4

Docker Engine:

* 29.10.2

## How to collect performance metrics

Create `docker/prometheus/.env`:

```shell
# Replace with the IP address of your target machine.
TARGET_IPADDR=192.168.1.23

cat <<EOF >docker/prometheus/.env
TARGET_IPADDR=$TARGET_IPADDR
TZ=Asia/Tokyo
EOF
```

Launch a Prometheus server on the local PC:

```shell
docker compose -f docker/prometheus/compose.yaml up -d
```

Setup a remote environment for performance measurements:

```shell
# Replace with your target server.
TARGET=rpi

# Replace with the IP address of your Mirakurun-compatible upstream server.
UPSTREAM_IPADDR=192.168.2.34

sh remote.sh -r $TARGET setup $UPSTREAM_IPADDR
```

Perform measurement for each container:

```shell
# Replace with your target server.
TARGET=rpi

# mirakc-alpine
bash remote.sh -r $TARGET up mirakc-alpine
# Wait several minutes for the target server to go steady, then:
bash measure.sh http://${TARGET}:40772 10m >/dev/null
bash remote.sh -r $TARGET down

# mirakc-debian
bash remote.sh -r $TARGET up mirakc-debian
bash measure.sh http://${TARGET}:40773 10m >/dev/null
bash remote.sh -r $TARGET down

# mirakurun
bash remote.sh -r $TARGET up mirakurun
bash measure.sh http://${TARGET}:40774 10m >/dev/null
bash remote.sh -r $TARGET down
```

The command above performs:

* Receiving TS streams from 3 GR and 3 BS services for 10 minutes
* Collecting system metrics by using [Prometheus] and [node_exporter]
* Counting the number of dropped TS packets by using [@chinachu/aribts]

Several hundreds or thousands of dropped packets were sometimes detected during
the performance measurement.  The same situation also occurred in Mirakurun.

[Raspberry Pi OS (64-bit)]: https://www.raspberrypi.com/software/operating-systems/#raspberry-pi-os-64-bit
[Prometheus]: https://prometheus.io/
[node_exporter]: https://github.com/prometheus/node_exporter
[@chinachu/aribts]: https://github.com/Chinachu/node-aribts
