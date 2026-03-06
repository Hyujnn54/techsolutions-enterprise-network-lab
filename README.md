# TechSolutions Enterprise Network and Monitoring Lab

Enterprise infrastructure project built in GNS3 for a fictional company, TechSolutions SARL. The environment simulates a multi-department network with segmented LANs, a routed backbone, centralized Internet access, and an IT-operated monitoring platform.

## Project Summary

This was a 5-person university team project. Each member handled a major part of the infrastructure. I was responsible for the IT department and also contributed to the broader networking side of the platform.

The final system included:
- Department-based segmentation
- Backbone connectivity between departments
- Dynamic routing with OSPF
- Centralized NAT for Internet access
- Linux-based service deployment in GNS3
- Monitoring with Prometheus, Grafana, and Node Exporter
- Firewall restrictions limiting dashboard access to the IT department

## My Contribution

I contributed to both the networking and monitoring parts of the project.

- Built the IT department segment as part of the overall enterprise topology
- Worked on subnetting, addressing, and department-level network setup
- Contributed to backbone integration and inter-department connectivity
- Deployed Linux virtual machines inside the GNS3 environment
- Installed and configured Prometheus, Grafana, and Node Exporter
- Applied firewall rules so only the IT department could access the monitoring dashboards
- Helped verify connectivity, routing behavior, monitoring visibility, and access control

## Technical Scope

### Network Architecture

- Multiple departments connected through a backbone topology
- Point-to-point links between routers
- OSPF for route propagation and convergence
- NAT for outbound Internet access
- Static addressing for critical servers

### Services and Operations

- Monitoring platform hosted by the IT department
- Prometheus for metrics collection
- Grafana for dashboards and visualization
- Node Exporter for host metrics
- Linux-based virtual machines integrated into the lab

### Security Controls

- Separation between departmental LANs and the backbone
- Restricted access to sensitive operational services
- Firewall policies protecting Prometheus and Grafana
- Access to monitoring dashboards limited to the IT department

## Technologies Used

GNS3, Linux, OSPF, DHCP, DNS, NAT, Prometheus, Grafana, Node Exporter, firewall configuration

## Documentation

- Project report: [systeme-et-reseau-report.pdf](systeme-et-reseau-report.pdf)

## Screenshots

### Backbone Topology

![Backbone topology](backbone-topology.png)

### IT Department Topology

![IT department topology](it-department-topology.png)

### OSPF Routing Evidence

![OSPF neighbors](backbone-ospf-neighbors.png)

![OSPF routes](backbone-ospf-routes.png)

### Monitoring Platform

![Grafana dashboard](grafana-dashboard.png)

![Prometheus connection proof](prometheus-connection-proof.png)

### Firewall and Access Control

![IT department firewall](it-department-firewall.png)
