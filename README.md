# Small Business Network Infrastructure Lab

## Project Overview

I built and configured a simulated small business network using Cisco Packet Tracer. The network connects six computers across three departments: IT, Human Resources, and Finance.

The purpose of this project was to gain hands-on experience with network infrastructure, network segmentation, routing, automatic IP addressing, and basic network security.

## Download Project

[Download Cisco Packet Tracer Lab (.pkt)](https://github.com/Nicholas4916/small-business-network-lab/raw/main/Small-Business-Network.pkt)

Requires Cisco Packet Tracer 9.0.1 or a compatible version to run the simulation.

## Network Topology

![Network Topology](screenshots/network-topology.png)

## Technologies Used

- Cisco Packet Tracer 9.0.1
- Cisco IOS
- Cisco 2911 Router
- Cisco 2960-24TT Switch
- IPv4 Addressing and Subnetting
- Virtual Local Area Networks (VLANs)
- DHCP
- 802.1Q Trunking
- Inter-VLAN Routing
- Access Control Lists (ACLs)

## Network Configuration

| Department | VLAN | Subnet | Default Gateway |
|---|---|---|---|
| IT | 10 | 192.168.10.0/24 | 192.168.10.1 |
| Human Resources | 20 | 192.168.20.0/24 | 192.168.20.1 |
| Finance | 30 | 192.168.30.0/24 | 192.168.30.1 |

## Implementation

- Configured three departmental VLANs.
- Assigned six switch access ports to their respective VLANs.
- Configured an 802.1Q trunk connection.
- Implemented router-on-a-stick inter-VLAN routing.
- Created three DHCP pools for automatic IP assignment.
- Configured an extended ACL to restrict HR traffic destined for Finance.
- Tested network connectivity and security policies.

## DHCP Results

All six computers successfully received IP addresses automatically.

| Department | Assigned IP Addresses |
|---|---|
| IT | 192.168.10.11 - 192.168.10.12 |
| HR | 192.168.20.11 - 192.168.20.12 |
| Finance | 192.168.30.11 - 192.168.30.12 |

## Connectivity and Security Testing

| Test | Packet Loss | Result |
|---|---|---|
| IT to IT | 0% | Passed |
| IT to HR | 0% | Passed |
| IT to Finance | 0% | Passed |
| IT to Default Gateway | 0% | Passed |
| HR to Finance (after ACL) | 100% | Blocked as intended |
| HR to IT (after ACL) | 0% | Passed |

The initial inter-VLAN ping tests experienced minor packet loss, likely due to ARP resolution. Repeated tests achieved 0% packet loss.

## Network Security

An extended access control list was applied to the HR router subinterface to prevent IPv4 traffic from HR from reaching the Finance network while permitting other traffic.

The ACL is stateless, so it also restricts HR replies to Finance-initiated connections.

## Configuration and Testing Evidence

### VLAN Configuration
Switch configuration showing departmental VLANs and network segmentation.

![VLAN Configuration](screenshots/vlan-configuration.png)

### Router Configuration
Router configuration for inter-VLAN routing and network communication.

![Router Configuration](screenshots/router-configuration.png)

### DHCP Bindings
Verification of automatic IP address assignments across departments.

![DHCP Bindings](screenshots/dhcp-bindings.png)

### Connectivity Testing
Verification of network communication between devices.

![Connectivity Testing](screenshots/connectivity-test.png)

### Access Control Testing
Verification of traffic restrictions between the HR and Finance departments.

![ACL Testing](screenshots/acl-test.webp)


## Device Configuration Files

The following Cisco IOS configuration files document
the network infrastructure implemented in this lab.

- [Router Configuration](configurations/router-config.txt)
- [Switch Configuration](configurations/switch-config.txt)

## Troubleshooting

| Issue | Possible Cause | Troubleshooting Method |
|---|---|---|
| Initial packet loss | ARP resolution | Repeat ping tests |
| Incorrect IP assignment | DHCP or VLAN configuration | Verify DHCP pools and VLAN assignments |
| Failed inter-VLAN communication | Trunk or router configuration | Verify trunk ports and router subinterfaces |
| Unauthorized network access | Incorrect ACL configuration | Review ACL rules and interface placement |

## Future Improvements

- Disable unused switch ports.
- Implement switch port security.
- Configure secure remote administration using SSH.
- Introduce centralized network monitoring.
- Implement stateful firewall policies.
- Expand the network with additional departments.

## Skills Developed

- Network infrastructure configuration
- Cisco IOS command-line interface
- Network segmentation
- Router and switch administration
- IP address management
- Network troubleshooting
- Network security fundamentals
- Technical documentation

## Running the Project

1. Download Small-Business-Network.pkt.
2. Open the file in Cisco Packet Tracer.
3. Inspect the router and switch configurations.
4. Test connectivity using the PC command prompt.

## Project Information

Completed: December 2026

This project was completed as a guided, hands-on networking lab to develop practical IT and cybersecurity skills.

## Author

Nicholas Davis

Information Technology Student

Florida A&M University | Class of 2029

Portfolio: https://nicholas4916.github.io/

LinkedIn: https://www.linkedin.com/in/nicholas-davis3/
