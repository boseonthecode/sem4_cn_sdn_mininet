# SDN Firewall using POX and Mininet

## Problem Statement
The objective of this project is to design and implement an SDN-based firewall using the POX network controller and a Mininet-simulated network environment. The system functions as a standard Level-2 learning switch for standard traffic but contains specific firewall logic to drop matched traffic (e.g., dropping packets between `10.0.0.1` and `10.0.0.3`) dynamically via OpenFlow rules.

## Setup and Execution Steps

### 1. Start the Mininet Topology
Run the following commands to first clear any existing mininet topologies, and then launch the custom topology (`topo.py`) with a remote controller:
```bash
sudo mn -c
sudo mn --custom topo.py --topo firewalltopo --controller=remote,ip=127.0.0.1,port=6633 --mac --switch ovs,protocols=OpenFlow10
```

![Mininet Initialization](./screenshots/mininet_initialization.png)

### 2. Start the POX Controller
In a separate terminal window, start the POX controller and load the custom firewall script (`firewall.py`):
```bash
# Assuming POX is properly installed and the firewall script is in the corresponding POX module directory
./pox.py log.level --DEBUG openflow.of_01 forwarding.firewall
```

![POX Controller Logs](./screenshots/pox_logs.png)

## Expected Output
Once the POX controller and Mininet are successfully connected:
1. **Allowed Traffic:** Hosts `h1` and `h2`, as well as `h2` and `h3`, should be able to communicate and ping each other successfully. 
2. **Blocked Traffic:** Pings or any communication originating from `h1` (10.0.0.1) to `h3` (10.0.0.3) should fail and be dropped due to the injected firewall rule.

![Ping Tests](./screenshots/ping_tests.png)

Testing bandwidth verification with `iperf`:
![iperf Test](./screenshots/iperf_test.png)

## Proof of Execution

### Flow Tables
The following screenshot displays the flow tables loaded onto the OpenvSwitch, detailing exactly what traffic matches our explicit `DROP` rules vs what relies on the normal `FORWARD` MAC-learning routes:

![Flow Table Status](./screenshots/flow_table.png)
