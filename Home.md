Welcome to the Catalyst Center Cisco Validated Playbooks wiki!


# [Catalyst Center Cisco Validated Playbooks support](https://github.com/cisco-en-programmability/catalyst-center-ansible-iac?tab=readme-ov-file#raising-an-issue-or-enhanceent-request)

# [Catalyst Center Cisco Validated Playbooks](https://github.com/cisco-en-programmability/catalyst-center-ansible-iac)

# Catalyst Center Cisco Validated Playbooks
This repository provides Cisco-validated Ansible playbooks to automate Catalyst Center configurations, accelerating your network automation journey. 
It includes:

## Ready-to-use playbooks: 
Streamline Catalyst Center provisioning with ready-to-use Ansible playbooks. Automate configurations and simplify network management tasks.

## Input validation schemas: 
Yamale-based input validation schemas ensure user input accuracy for the playbooks by validating user input before execution. This significantly reduces the potential for human error and ensures consistent, reliable results. Prevent costly mistakes and maintain configuration integrity with automated input checks.

## Comprehensive guides: 
Comprehensive guides provide detailed instructions and practical examples for various Catalyst Center configuration use cases. Learn how to  deploy, update, and maintain your network infrastructure with step-by-step guidance and best practices.  These resources empower you to effectively manage your network throughout its lifecycle.

## Sample inputs: 
Jumpstart your automation journey with sample input files that demonstrate proper formatting and supported values. Quickly create your own input configurations by adapting these examples, saving time and reducing errors. Use these pre-populated templates as a foundation for customizing your Catalyst Center deployments.

## Sample Jinja Based template:
Enhance scalability and flexibility with Jinja-based template support.  These templates empower you to dynamically generate input configurations, adapting to various deployments with ease.  Simplify complex configurations and streamline repetitive tasks by leveraging the power of Jinja templating within your Ansible playbooks.

### Embrace infrastructure as code and manage your entire Catalyst Center configuration through Git. This repository provides the tools and guidance to make Git your single source of truth, ensuring:

Complete version control: Track every change and easily revert to previous states.
Increased collaboration: Simplify teamwork with a centralized and transparent platform.
Improved reliability: Reduce errors and ensure consistent configurations across your network.
Simplified deployments: Automate updates and rollbacks with confidence.
# Enterprise Usecases
![Alt text](https://github.com/cisco-en-programmability/catalyst-center-ansible-iac/blob/main/images/enterpriseUsecases.png)

# Table of Contents
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Usage](#usage)
- [Examples](#examples)
- [Update](#update)
- [Contributing](#contributing)
- [License](#license)
- Cisco Validated Playbooks usage guides

## Day0 Configurations (Access and Integrations)
- [Catalyst Center Role Based Access Control and Users Management](https://github.com/cisco-en-programmability/catalyst-center-ansible-iac/blob/main/workflows/users_and_roles/README.md)
- [Catalyst Center ISE and AAA Servers Integration](https://github.com/cisco-en-programmability/catalyst-center-ansible-iac/blob/main/workflows/ise_radius_integration/#readme)

## Day1 Configurations (Design and Discovery)
- [Catalyst Center Site Hierarchy and Floor Maps design](https://github.com/cisco-en-programmability/catalyst-center-ansible-iac/blob/main/workflows/site_hierarchy/#readme)
- [Catalyst Center Device Credentials configurations and assignment](https://github.com/cisco-en-programmability/catalyst-center-ansible-iac/blob/main/workflows/device_credentials/#readme)
- [Catalyst Center Network Settings (Servers, Banners, TZ, SNMP, Logging, Telemetry Management](https://github.com/cisco-en-programmability/catalyst-center-ansible-iac/blob/main/workflows/network_settings/#readme)
- [Catalyst Center Network Settings Global Ip Pools and Site Pools reservation Management](https://github.com/cisco-en-programmability/catalyst-center-ansible-iac/blob/main/workflows/network_settings/#readme)
- [Catalyst Center Devces Discovery](https://github.com/cisco-en-programmability/catalyst-center-ansible-iac/blob/main/workflows/device_discovery/#readme)
- [Catalyst Center Device Inventory and device management](https://github.com/cisco-en-programmability/catalyst-center-ansible-iac/blob/main/workflows/workflows/inventory#readme)
- [Catalyst Center Plug and Play Device Onboarding](https://github.com/cisco-en-programmability/catalyst-center-ansible-iac/blob/main/workflows/plug_and_play/README.md)
- [Catalyst Center Device Provisioning and Re-Provisioning Management](https://github.com/cisco-en-programmability/catalyst-center-ansible-iac/blob/main/workflows/provision/README.md)

## Day2 Configurations (Underlay automation and SD Access fabric)
- [Catalyst Cennter Underlay Automation (LAN Automation) Management](https://github.com/cisco-en-programmability/catalyst-center-ansible-iac/blob/main/workflows/lan_automation/#readme)
- [Catalyst Center SDA Fabric Site and Fabric Zones](https://github.com/cisco-en-programmability/catalyst-center-ansible-iac/blob/main/workflows/sda_fabric_sites_zones/README.md)
- [Catalyst Center SDA Fabric Transits (IP and SDA) Management](https://github.com/cisco-en-programmability/catalyst-center-ansible-iac/blob/main/workflows/sda_fabric_transits/README.md)
- [Catalyst Center Virtual Networks and L3 Anycast Gateways and L2 Vlans](https://github.com/cisco-en-programmability/catalyst-center-ansible-iac/blob/main/workflows/sda_virtual_networks_l2l3_gateways/README.md)
- [Catalyst Center SDA Fabric Device assignment to fabric sites and zones](https://github.com/cisco-en-programmability/catalyst-center-ansible-iac/blob/main/workflows/sda_fabric_device_roles/README.md)
- [Catalyst Center SDA Fabric Devices and Host Onboarding](https://github.com/cisco-en-programmability/catalyst-center-ansible-iac/blob/main/workflows/sda_hostonboarding/README.md)
- [Catalyst Center SDA Extranet Policies Management](https://github.com/cisco-en-programmability/catalyst-center-ansible-iac/blob/main/workflows/sda_fabric_extranet_policy/README.md)

## DayN Operation (Software Upgrade, Compliance, Events, Provisioning, backups and Assurance)
- [Catalyst Center Devces Software image management (SWIM)](https://github.com/cisco-en-programmability/catalyst-center-ansible-iac/blob/main/workflows/swim/README.md)
- [Catalyst Center Device compliance and remidiation](https://github.com/cisco-en-programmability/catalyst-center-ansible-iac/blob/main/workflows/network_compliance/README.md)
- [Catalyst Center Notification Destination and Events Subscription](https://github.com/cisco-en-programmability/catalyst-center-ansible-iac/blob/main/workflows/events_and_notifications/README.md)
- [Catalyst Center Devices Replacement Management](https://github.com/cisco-en-programmability/catalyst-center-ansible-iac/blob/main/workflows/device_replacement_rma/README.md)
- [Catalyst Center Access Point Provisioning and Access Point Configuration Management](hhttps://github.com/cisco-en-programmability/catalyst-center-ansible-iac/blob/main/workflows/wireless_ap_config/README.md)
- [Device Configuration Customization using Catalyst Center Templates](https://github.com/cisco-en-programmability/catalyst-center-ansible-iac/blob/main/workflows/device_templates/README.md)
- [Catalyst Center managed network devices configurations backup management](https://github.com/cisco-en-programmability/catalyst-center-ansible-iac/blob/main/workflows/device_config_backup/README.md)

## Demo Videos
[IaC Demo Videos](http://3.136.0.140/index.html)

# Compatibility Matrix
| Deployed Catalyst Center Version   | Catalyst Center Version in Input   | Ansible Galaxy collection (cisco.dnac)Version    | Python SDK (dnacentersdk) Version    |
| :--------------------------------: | :--------------------------------: | :-----------------------: | :-------------------: |
| 2.3.5.3 | 2.3.5.3   | latest   | latest |
| 2.3.5.5 | 2.3.5.3   | latest   | latest |
| 2.3.5.6 | 2.3.5.3   | latest   | latest |
| 2.3.7.6 | 2.3.7.6   | latest   | latest |
| 2.3.7.7 | 2.3.7.6   | latest   | latest |

# Released Versions
v2.3.7.6.1