Using Ansible together with Catalyst Center site workflow module (cisco.dnac.site_workflow_manager) lets you streamline site hierarchy design and management for update and deletion with a workflow-based approach. The Network Hierarchy Ansible modules currently does not support uploading Floor MAPs to floors. Module will be enhanced in later when maps APIs available in Catalyst Center to upload Floor MAPs for the created floor.

# Catalyst Center site_workflow_manager Module Parameters:
Refer the following link for parameters description and playbook samples.  
https://cisco-en-programmability.github.io/dnacenter-ansible/v6.11.0/plugins/site_workflow_manager_module.html

## Network Site Hierarchy Playbook: 
site_hierarchy_playbook.yml
https://github.com/DNACENSolutions/dnac_ansible_workflows/blob/main/workflows/sites/playbook/site_hierarchy_playbook.yml

# Creating Site Design Variables File:

## Hierarchical Ordering of sites in Var Files:
### Top-down structure: 
Arrange site variables in your files so that parent sites appear before their child sites. This mirrors the logical structure of your network hierarchy.
### The ordering should be kept in the following orders:
* Global
* Area
* Building
* Floor
### Enforcing Name Consistency:
* In your variable files, make sure the “parent_site” value of each site matches exactly with the “site_heirarchy” of its parent. This keeps referential integrity within your configuration.
### Modularization of Site Var Files:
* Breakdown your site information into smaller, individual site variable files.  (e.g., global_hq_vars.yaml, west_coast_vars.yaml, etc.).
* This will help achieve best optimized operations on site i.e., update and low API calls for ansible.
### Enable sites verification using config_verify:
* Post site creation added validation is done using GET apis to validation configuration is created in Catalyst Center. This is optional and enabling this will add added time, enabling this is helpful in DEV environment to cross validation of created configs. 
### Country names:
Building address inputs to be supported per the GUI MAPs acceptable values. Here is the list of supported country names in the address field:

### Sample site vars file: 
site_hierarchy_design_vars_.yml
https://github.com/DNACENSolutions/dnac_ansible_workflows/blob/main/workflows/sites/vars/site_hierarchy_design_vars_.yml


