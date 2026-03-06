# TechSolutions Enterprise Network and Monitoring Lab

Enterprise network project modeled in GNS3 for a fictional company, TechSolutions SARL. The project simulates a multi-department infrastructure with segmented LANs, a routed backbone, centralized Internet access, and an IT-operated monitoring platform.

## Overview

This project was built as a 5-person university team project. Each team member was responsible for a major part of the infrastructure. My main responsibility was the IT department, while also contributing to the broader network design and integration.

The final environment included:
- Department-based LAN segmentation
- Backbone interconnection between departments
- Dynamic routing with OSPF
- Centralized NAT for Internet access
- Linux-based service deployment
- Monitoring with Prometheus, Grafana, and Node Exporter
- Firewall restrictions to limit monitoring access to the IT department

## My Contribution

I worked on both the networking and monitoring sides of the project.

- Designed and built the IT department segment
- Worked on subnetting, addressing, and department-level network setup
- Contributed to backbone integration and inter-department connectivity
- Deployed Linux virtual machines inside the GNS3 environment
- Installed and configured Prometheus, Grafana, and Node Exporter
- Applied firewall rules so only the IT department could access the monitoring dashboards
- Helped validate connectivity, access control, and service availability

## Architecture Summary

The infrastructure was organized around a backbone connecting multiple departments:
- Marketing
- IT
- Database
- Collaboration

Each department had its own LAN, router, hosts, and services. The backbone used point-to-point links and OSPF to distribute routes dynamically. Internet access was centralized through NAT on the backbone side.

## Core Network Features

- Multi-department segmentation with dedicated subnets
- Department routers connected through a backbone topology
- OSPF for route exchange and automatic convergence
- NAT for outbound Internet access
- Static addressing for servers
- Controlled access to sensitive internal services

## Monitoring Stack

The IT department hosted the monitoring environment.

- Prometheus for metrics collection and storage
- Grafana for dashboards and visualization
- Node Exporter for host-level metrics
- Linux virtual machines used as monitoring servers
- Firewall policy restricting dashboard access to the IT department only

## Security Controls

- Separation between department LANs and the backbone
- Department-based access boundaries
- Firewall rules protecting monitoring endpoints
- Restricted access to operational dashboards
- Internal service exposure controlled by role and network policy

## Technologies Used

- GNS3
- Linux
- OSPF
- DHCP
- DNS
- NAT
- Prometheus
- Grafana
- Node Exporter
- Firewall configuration

## Repository Structure

```text
techsolutions-enterprise-network-lab/
├─ README.md
├─ docs/
├─ images/
└─ configs/
```

## Documentation

Supporting documentation is available in the docs folder.

- Project report: [docs/systeme-et-reseau-report.pdf](docs/systeme-et-reseau-report.pdf)
- OCR text extraction: [docs/extracted-report.txt](docs/extracted-report.txt)
- Presentation slides can be added later once exported or copied into the repo

## Suggested Screenshots To Add

Add exported images from the original PDF into the images folder.

- Full topology overview
- IT department topology
- Addressing plan or subnetting table
- OSPF or routing proof
- Grafana dashboard
- Prometheus targets or scrape configuration
- Firewall or restricted-access proof

## Notes

Some details in the OCR extraction may need manual cleanup before public publication. Verify IP masks, addressing tables, and command snippets against the original PDF before publishing the final version.
