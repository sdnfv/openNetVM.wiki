Pktgen is a convenient tool that lets a user customize and generate packets for multi-node testing purposes. A step-by-step installation guide may be found on the [README](https://github.com/sdnfv/openNetVM-dev/blob/master/tools/Pktgen/README.md). User-friendly customization is offered through the Lua [configuration file](https://github.com/sdnfv/openNetVM-dev/blob/master/tools/Pktgen/openNetVM-Scripts/pktgen-config.lua).
### Customizing packets
Several customization functions are offered in the Lua configuration file. <br>Setting the byte size of packets is important for performance testing. The Lua configuration file allows users to do this: <br><br>
`pktgen.set("all", "size", 64)`
<br><br>
If you wish to specify the protocol of each packet, this can be done by modifying the following configuration: <br><br>`pktgen.set_proto("all", "udp");` <br><br>
Pktgen currently supports TCP/UDP/ICMP protocols. 

### Transmitting packets
Before running the openNetVM manager, assure that your receiving node has at least one 10Gb network interface bound to the igb_uio module (see dpdk/usertools). The Pktgen node must also configure a 10Gb interface in this manner. Run the manager with a port mask argument of 1 (e.g `./go.sh 0,1,2 1 0xf0 -s stdout`). After proper Pktgen installation, modify the Lua configuration script to have the correct MAC address here: <br><br>
`pktgen.set_mac("0", "90:e2:ba:5e:73:6c");` 
<br><br>
Begin transmitting packets to the correct port by running `./run-pktgen.sh 1`. A command line prompt will allow you to input `start all` to begin transmitting the number packets specified in the Lua configuration script.
