# PIM Assignment with Azure AD Groups

RBAC roles are scoped at the correct level (Management Group, Subscription or Resource Group) in accordance with the principle of least privilege. Azure AD PIM security groups are used to assign users to the scoped resource. This ensures Azure resources are accessed by the necessary/appropriate individual(s) based on their roles and responsibilities.

## Management Groups
Only reader roles are assigned at the management group scope. Following the principle of least privileged access, if roles such as owner or contributor are assigned at a subscription level, then this reduces the blast radius of a compromised account to that of the subscription and no others.

## Subscriptions
Azure AD groups are created and assigned built-in roles of Reader, Owner, Contributor and User Access Administrator at the subscription levels.  This simplify administration of security through addition or removal of user accounts to groups with appropriate levels of privilege.

## Resource Groups
Reader, Owner, and Contributor groups are created at the resource group level to allow granular permissions to be applied as needed at the variety of different levels.

## deployPIM.yml
The [PIM YAML deployment](https://github.com/risualLtd/ris-CloudInfra-ALZ-NEP/blob/main/deployPIM.yml) has the below variables for the resource group assignment that will need to be updated:
*   MgmtDiagstoreResourceGroupName
*   IdeDiagResourceGroupName
*   ConDiagResourceGroupName
*   PlzDiagResourceGroupName
*   MgmtLoggingResourceGroupName
*   MgmtMonitoringResourceGroupName
*   IdeKvResourceGroupName
*   IdeNetworkingResourceGroupName
*   IdeDiagstoreResourceGroupName
*   IdeMonitoringResourceGroupName
*   ConNetworkingResourceGroupName
*   ConKeyVaultResourceGroupName
*   ConDiagstoreResourceGroupName
*   ConMonitoringResourceGroupName
*   PlzMonitoringResourceGroupName
*   PlzNetworkingResourceGroupName
*   PlzDiagstoreResourceGroupName