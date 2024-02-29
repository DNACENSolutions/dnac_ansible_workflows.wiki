Streamlines the management of device credentials within a Cisco Catalyst Center also Known with DNA Center earlier. 
Key Functions includes:
# Creating Global Device Credentials:
Establishes new sets of credentials (e.g., CLI usernames, passwords, SNMP, HTTPS etc ) that can be applied across multiple network devices within the Catalyst Center domain.
## Updating Global Device Credentials:
Modifies existing global credentials, ensuring they remain current and secure.
### Deleting Global Device Credentials:
Removes global credentials that are no longer needed.
### Assigning Credentials to Sites:
Links specific global device credentials to chosen sites within your network. This allows for targeted and efficient credential deployment across the managed infrastructure.

## Catalyst Center cisco.dnac.device_credential_workflow_manager Module Parameters: 
Refer the module parameters at
https://cisco-en-programmability.github.io/dnacenter-ansible/v6.11.0/plugins/discovery_workflow_manager_module.html

## Sample Device Credentials Playbook: 
device_credentials.yml
https://github.com/DNACENSolutions/dnac_ansible_workflows/blob/main/workflows/device_credentials/playbook/device_credentials_playbook.yml

# Creating Device Credentials VARS_FILE:

### CLI credentials same username with different passwords:
* Duplicate username CLI Names with different passwords are supported, hoever keep a different description for CLI credentials which has same username for distinguishing the credentials for assignment to sites.
### Enable sites verification using config_verify:
Post site creation added validation is done using GET apis to validation configuration is created in Catalyst Center. This is optional and enabling this will add more time, enabling this is helpful in DEV environment to cross validation of created configs. 

## Sample Device Credentials vars file: 
device_credentials_vars_file.yml
https://github.com/DNACENSolutions/dnac_ansible_workflows/blob/main/workflows/device_credentials/vars/device_credentials_vars.yml


