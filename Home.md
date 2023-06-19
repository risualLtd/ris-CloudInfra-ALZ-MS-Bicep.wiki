<!-- markdownlint-disable -->
## PDS Azure Landing Zones Bicep Repo - Wiki
<!-- markdownlint-restore -->

![](https://github.com/Azure/ALZ-Bicep/wiki/media/bicep-logo.png)

Welcome to the wiki of the PDS Azure Landing Zones Bicep repo. This repo contains the Azure Landing Zone Bicep modules that help you create and implement the [Azure Landing Zone Conceptual Architecture](https://learn.microsoft.com/azure/cloud-adoption-framework/ready/landing-zone/#azure-landing-zone-conceptual-architecture) for Police Forces and Fire Services as approved by the PDS in a modular approach.

Artefacts like policies and monitoring have been pulled down from the [`Azure/Enterprise-Scale` repo](https://github.com/Azure/Enterprise-Scale) and [`Azure/Monitor` repo](https://github.com/risualLtd/ris-CloudInfra-ALZ-Monitor) to ensure the latest Microsoft recommended policies and monitoring have been used.

> Have you seen Microsoft's latest page in the Azure Architecture Center here: [Azure landing zones - Bicep modules design considerations][aac_article]

## Navigation

* [Wiki Home][wiki_home]
* [Deployment Flow][wiki_deployment_flow]
  * [Network Topology: Hub and Spoke][wiki_deployment_flow_hs]
  * [Network Topology: Virtual WAN][wiki_deployment_flow_vwan]
  * [Zero Trust Networking Guide: Hub and Spoke][wiki_zt_networking]
* [Consumer Guide][wiki_consumer_guide]
  * [Accelerator][accelerator]
* [How Does ALZ-Bicep Implement Azure Policies?][wiki_policy_deep_dive]
  * [Adding Custom Azure Policy Definitions][wiki_policy_defs]
  * [Assigning Azure Policies][wiki_policy_assignments]
* [Contributing][wiki_contributing]
* [Telemetry Tracking Using Customer Usage Attribution (PID)][wiki_cuaid]
* [Azure Container Registry Deployment - Private Bicep Registry][wiki_acrdeploy]
* [Frequently Asked Questions][wiki_faq]
* [Sample Pipelines][wiki_pipelines]
  * [GitHub Actions][wiki_pipelines_gh]
  * [Azure DevOps][wiki_pipelines_ado]
* [Code Tours][code_tours]

## ALZ Architecture

The diagram below shows the future architecture of the Azure Landing Zone solution.

![](https://github.com/risualLtd/ris-CloudInfra-ALZ-MS-Bicep/blob/main/docs/wiki/media/enterprise-scale-architecture.png)

In the Microsoft Cloud Adoption Framework for Azure - Enterprise-scale landing zone architecture, several key components are involved, including management groups, subscriptions, resource groups, and resources. Let's look at each of these components:
* Management Groups: Management groups provide a hierarchical structure to organize and manage Azure resources effectively. They act as containers for subscriptions and enable centralized governance across multiple subscriptions. Management groups allow you to apply policies, access controls, and RBAC (Role-Based Access Control) permissions consistently across the hierarchy. They provide a way to logically group subscriptions based on business units, environments, or other organizational criteria.
* Subscriptions: Subscriptions are the fundamental unit of Azure resource management. They represent the billing and security boundaries within Azure. Each subscription has its own identity, limits, policies, and separate billing. In the enterprise-scale landing zone architecture, subscriptions are organized within management groups. Subscriptions are typically aligned with specific workloads, departments, projects, or environments. They allow you to allocate costs, apply governance policies, and manage resources within a controlled scope.
* Resource Groups: Resource groups provide a logical container for organizing and managing Azure resources. They are used to group related resources for a specific application, project, or environment. Resource groups enable centralized management, monitoring, and access control for resources within them. They also define the scope of resource-level permissions and policies. In the enterprise-scale landing zone architecture, resource groups are typically deployed within subscriptions.
* Resources: Resources in Azure represent the individual components that make up an application or service. They can be virtual machines, storage accounts, databases, virtual networks, web apps, or any other Azure service. Resources are created and managed within resource groups. Each resource has its own properties, configurations, and lifecycle. Resources are provisioned, configured, and operated based on the specific requirements of an application or workload.

In the enterprise-scale landing zone architecture, these components work together to provide a structured and scalable approach for managing Azure resources. The architecture defines the hierarchy and organization of management groups and subscriptions to enable centralized governance and control. Resource groups help logically group related resources, providing easier management and control within subscriptions. Resources represent the actual components of an application or service deployed in Azure and are managed within the appropriate resource groups.

## Azure Enablement Show Videos

We have created a short 3-part series of video on the Azure Enablement Show that can be found below:
<!-- markdownlint-disable -->
### Part 1 - Introduction to Azure Landing Zones Bicep

[![Part 1 - Introduction to Azure Landing Zones Bicep](https://img.youtube.com/vi/-pZNrH1GOxs/hqdefault.jpg)](https://aka.ms/azenable/94)

### Part 2 - Azure Landing Zones Bicep - Enabling platform services

[![Part 2 - Azure Landing Zones Bicep - Enabling platform services](https://img.youtube.com/vi/FNT0ZtUxYKQ/hqdefault.jpg)](https://aka.ms/azenable/95)

### Part 3 - Azure Landing Zones Bicep - Enabling landing zones

[![Part 3 - Azure Landing Zones Bicep - Enabling landing zones](https://img.youtube.com/vi/cZ7IN3zGbyM/hqdefault.jpg)](https://aka.ms/azenable/96)
<!-- markdownlint-restore -->





 [//]: # (************************)
 [//]: # (INSERT LINK LABELS BELOW)
 [//]: # (************************)

<!--
The following link references should be copied from `_sidebar.md` in the `./docs/wiki/` folder.
Replace `./` with `https://github.com/Azure/ALZ-Bicep/wiki/` when copying to here.
-->

[wiki_home]:                                  https://github.com/Azure/ALZ-Bicep/wiki/home "Wiki - Home"
[wiki_deployment_flow]:                            https://github.com/Azure/ALZ-Bicep/wiki/DeploymentFlow "Wiki - Deployment Flow"
[wiki_deployment_flow_hs]:                            https://github.com/Azure/ALZ-Bicep/wiki/DeploymentFlowHS "Wiki - Deployment Flow - Hub and Spoke"
[wiki_deployment_flow_vwan]:                            https://github.com/Azure/ALZ-Bicep/wiki/DeploymentFlowVWAN "Wiki - Deployment Flow - Virtual WAN"
[wiki_consumer_guide]:                          https://github.com/Azure/ALZ-Bicep/wiki/ConsumerGuide "Wiki - Consumer Guide"
[wiki_accelerator]:                          https://github.com/Azure/ALZ-Bicep/wiki/Accelerator "Wiki - Consumer Guide - Accelerator"
[wiki_policy_deep_dive]:                        https://github.com/Azure/ALZ-Bicep/wiki/PolicyDeepDive "Wiki - Policy Deep Dive"
[wiki_policy_defs]:                        https://github.com/Azure/ALZ-Bicep/wiki/AddingPolicyDefs "Wiki - Policy Definitions"
[wiki_policy_assignments]:                        https://github.com/Azure/ALZ-Bicep/wiki/AssigningPolicies "Wiki - Policy Assignments"
[wiki_contributing]:                          https://github.com/Azure/ALZ-Bicep/wiki/Contributing "Wiki - Contributing"
[wiki_acrdeploy]:                          https://github.com/Azure/ALZ-Bicep/wiki/ACRDeployment "Wiki - Private Bicep Registry"
[wiki_cuaid]:                          https://github.com/Azure/ALZ-Bicep/wiki/CustomerUsage "Wiki - Telemetry Usage ID"
[wiki_faq]:                          https://github.com/Azure/ALZ-Bicep/wiki/FAQ "Wiki - FAQs"
[wiki_pipelines]:                          https://github.com/Azure/ALZ-Bicep/wiki/PipelinesOverview "Wiki - Sample Pipelines"
[wiki_pipelines_gh]:                          https://github.com/Azure/ALZ-Bicep/wiki/PipelinesGitHub "Wiki - Sample Pipelines - GitHub Actions"
[wiki_pipelines_ado]:                          https://github.com/Azure/ALZ-Bicep/wiki/PipelinesADO "Wiki - Sample Pipelines - Azure DevOps"
[code_tours]:                                   https://github.com/Azure/ALZ-Bicep/wiki/CodeTour "Wiki - Code tours"
[aes_part_1]:                                   https://aka.ms/azenable/94 "Part 1 - Introduction to Azure Landing Zones Bicep"
[aes_part_2]:                                   https://aka.ms/azenable/95 "Part 2 - Enabling platform services"
[aes_part_3]:                                   https://aka.ms/azenable/96 "Part 3 - Enabling landing zones"
[aac_article]:                                  https://learn.microsoft.com/azure/architecture/landing-zones/bicep/landing-zone-bicep "Azure Architecture Center - Azure landing zones - Bicep modules design considerations"
[accelerator]:                                https://github.com/Azure/ALZ-Bicep/wiki/Accelerator "Accelerator"
[wiki_zt_networking]:                        https://github.com/Azure/ALZ-Bicep/wiki/DeploymentGuideHSZT "Zero Trust Networking Guide: Hub and Spoke"

