# splunk-active-directory-lab

A safe, isolated home lab for collecting Active Directory and Windows telemetry in Splunk and building defensive detections.

## Planned lab topology

The diagram below shows the planned layout. It is a design reference; the machines and forwarding configuration may not yet be installed or connected exactly this way.

![Planned Active Directory and Splunk lab topology](assets/lab-topology.png)

### Systems and roles

| System | Address shown | Planned role |
| --- | --- | --- |
| Splunk server | `192.168.10.10` | Receive, index, search, and visualize lab telemetry. |
| Active Directory server | `192.168.10.7` | Provide directory services and generate Windows/AD events. Sysmon and the Splunk Universal Forwarder are shown on this host. |
| Windows 10 workstation | DHCP | Domain-connected endpoint with Sysmon and the Splunk Universal Forwarder. Atomic Red Team is shown for generating controlled test activity. |
| Kali Linux workstation | `192.168.10.250` | Lab testing workstation for authorized exercises. |
| Router and switch | — | Connect the lab systems; the router provides the depicted Internet connection. |

### How telemetry will flow

1. Normal Windows and Active Directory activity, along with controlled lab exercises, generates event data.
2. Sysmon records selected endpoint activity. Windows event logs are also collected.
3. The Universal Forwarders send configured event data from the Windows systems to Splunk.
4. Splunk indexes the data so it can be searched, visualized, and used to develop and validate defensive detections.

### Safety and setup notes

- Keep testing limited to systems in this lab that you own or are authorized to test. Do not expose the domain controller directly to the public Internet.
- Use suitable firewall rules and network isolation for the lab. The Internet connection in the diagram is an intended route, not a recommendation to make lab services publicly reachable.
- The Windows 10 address is assigned by DHCP in the diagram. A DHCP reservation can keep its address predictable for Splunk configuration.
- Configure and verify the Splunk receiving input and each forwarder's destination before expecting events to appear. The diagram does not specify those settings.
