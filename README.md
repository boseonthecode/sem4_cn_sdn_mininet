# SDN Firewall using POX and Mininet

## Problem Statement
The objective of this project is to design and implement an SDN-based firewall using the POX network controller and a Mininet-simulated network environment. The system functions as a standard Level-2 learning switch for standard traffic but contains specific firewall logic to drop matched traffic (e.g., dropping packets between `10.0.0.1` and `10.0.0.3`) dynamically via OpenFlow rules.

## Prerequisites and Installation

To run this project, you need Mininet and the POX controller installed on a Linux environment (Ubuntu/Debian recommended).

### 1. Install Mininet
Open your terminal and run the following to install Mininet and its dependencies:
```bash
sudo apt update
sudo apt install mininet
```
*(Note: Tools like `xterm`, `wireshark`, and `iperf` are heavily used for network deep-dives and might need to be installed manually if they don't come bundled).*

### 2. Download POX Controller
Clone the official POX repository to your home directory (or your preferred workspace):
```bash
git clone https://github.com/noxrepo/pox.git
```

## File Placement Setup

Before running the simulation, you need to ensure the project files are in the right places:
- **`topo.py`**: You can keep this anywhere. You will run the Mininet commands from the directory containing this file. 
- **`firewall.py`**: This script needs to be placed inside a directory where the POX controller can find it as a module. Copy the file into the POX `forwarding` directory:
  ```bash
  # Assuming you downloaded pox to your home directory
  cp firewall.py ~/pox/pox/forwarding/
  ```

## Setup and Execution Steps

### 1. Start the Mininet Topology
Navigate to the directory containing your `topo.py` script. First, clear any existing Mininet topologies, and then launch the custom topology with a remote controller:
```bash
sudo mn -c
sudo mn --custom topo.py --topo firewalltopo --controller=remote,ip=127.0.0.1,port=6633 --mac --switch ovs,protocols=OpenFlow10
```

![Mininet Initialization](./screenshots/mininet_initialization.png)

### 2. Start the POX Controller
Open a separate, new terminal window. Navigate to the root directory where you downloaded POX (`cd ~/pox`), and start the controller, telling it to load the `firewall` module:
```bash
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
