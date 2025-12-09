# Introduction
Power Platform Pipelines is a built-in feature that allows for Application Lifecycle Management (ALM) in the Power Platform/D365. This best practices guide will define how organisations can use Power Platform Pipelines in organisations of any size. This is not a how-to guide for using Power Platform Pipelines, more the strategy for implementation that enables use of Pipelines. 

There are multiple ALM methods available to Makers and Developers, each with advantages and disadvantages and whereas Power Platform Pipelines offer a great set of features, it’s important that any ALM methodology for projects or even entire organisations, be thoughtfully considered and implemented in line with those specific requirements.

"ALM isn’t a one-size-fits-all space, and we have designed Pipelines with that core principle at the forefront. Pipelines is a solution that has the power to work for everyone" - Microsoft


# Types of Power Platform Pipelines
There are two types of Power Platform Pipelines, each with their own advantages and disadvantages. Below is a table comparing them.

| Feature | Custom Host| Default Host | 
|--------------|-------------|-------------|
| Deploy to 2 environments | Yes| Yes|
| Deploy to 3 or more environments | Yes | Can be extended through Pipeline deployment app but not through solution UI|
| Delegated Deployments | Yes | No |
| Approvals | Yes | No |
| Additional Source Control | Extendable to GitHub, GIT Integration or other available Source Control repositories | GIT Integration |
| Storage requirement | 1GB per Custom Host and then storage on top of that | 0GB |
|Requires Managed Environments | Yes | Yes |



Whereas there is a clear advantage and more flexibility in Custom Host Pipelines, there are organisations where Default Host Pipelines would be the best option. Although not impossible to switch from Default Host to Custom later in development or applications lifetime, deploying all solutions through Pipelines from the start, is a better strategy,

Default Host Pipelines are ideal in the following use cases:

* Organisations that have limited database capacity for creating a dedicated environment for Pipelines
* Organisations that do not require additional customisations for deployments like approvals or additional source control
* Organisations that have 1 or 2 target environments
* Organisations where there is a small number of environments, both for development and test/production

For other scenarios, Custom Host Pipelines would work better and offer a great degree of flexibility.

# Environment Strategy
Custom Host Pipelines should be installed in their own dedicated environment and not in an environment that is used for development or testing. This is to prevent dependencies on solutions deployed or environments being reset/deleted and solution runs and files being deleted. For this reason, all Custom Host Environments should be created in a standalone Production type environment. This adds another layer or protection to solution files and runs as to reset or delete the environment, they need to be converted to a sandbox environment first. 

A single or a multi environment custom host Pipeline strategies are valid based on the size, shape, adoption and maker maturity in an organisation. The table below the advantages and disadvantages of each.

**Single Environment**
| Advantages | Disadvantages | 
|--------------|-------------|
| All Pipelines in a single place, so easy to find all solution files| Can be a significant overhead for large organisations| 
| Simple automation or platform features can automatically create Pipelines in the single environment| Multiple extensions in the the same environment could be cumbersome to maintain and monitor| 
| Centralised security and access to pipelines| Lack of visibility and control for parts of the organisation that may want it without further customisations| 
| All extending of Pipelines in a single environment|| 
| Less administration for managing and maintaining new and existing pipelines||




**Multi Environment**

| Advantages | Disadvantages | 
|--------------|-------------|
| Federated responsibilities to different parts of the organisation, empowering each department/BU.| Multiple environments to provision and govern| 
| More visibility for delegated admins| Requires buy-in from different departments/BUs to own the responsibility for the environments and Pipelines| 
| More control for delegated admins| | 
| Easier to manage and maintain extensions per pipeline and business area|| 


# Creation of Pipelines
Depending on the size of your organisation, whether you allow citizen developers/Makers or not, you may want to choose how pipelines are created.

## Anyone creates pipelines
Using the default pipeline or configuring the option for a [default custom host](https://learn.microsoft.com/en-gb/power-platform/alm/set-a-default-pipelines-host), Makers who navigate to the deployment tab the solution explorer will have the ability to create a pipeline for them to deploy through.

<img src="https://github.com/user-attachments/assets/daaad845-6c76-4835-b09c-5ad333b7d1e9" width="65%" height="65%">


This option offers the easiest solution to makers, giving them instant access to a pipeline. This is good for small organisations or organisations who trust their makers but don’t have the administrative team to automate or manually create and maintain pipelines.

## Administration team create pipelines
Admin teams could create pipelines manually in a single or multi environment strategy. This would allow them to control which pipelines connect to which environments and access to the pipelines.

The admin team can also force link pipelines to specific host environments, meaning that if personal/default host pipelines have been created previously, or different custom host pipelines were used; the admin team could ensure pipelines are created and linked to specific environments.
Manually creating pipelines is good for smaller organisations, where automating them might not be feasible or financially beneficial.

## Automatic creation of Pipelines 
For large or enterprise organisations that want to adopt Power Platform Pipelines as an ALM strategy, automatic creation of pipelines is important. Most likely the type of pipeline and environment strategy would be custom host and multi environment, so the administrative overhead to ensure this process is done correctly, would be big.

Automatic creation of pipelines, based on environment request/creation, enforces a specific naming convention, sharing/access model, less/no mistakes from human input, offers maximum flexibility across a single or multi environment setup and can be tied in with additional governance or adoption mechanisms.

It also helps restrict the creation of multiple pipelines for the same environments, as makers/pro-developers will not have the permissions to create pipelines in the custom host environments and as these environments are already tied to a host environment, the default host (personal pipelines) cannot be created. This prevents issues with multiple people creating multiple pipelines for the same environments and/or solutions, if this is not desired.

## Environment Groups
For multi environment strategies, aligning these to Environment Groups is a great method to ensure simplicity in pipeline setup. A single custom host per Environment Group, automatic creation of pipelines in those group for those environments, makes this configuration easy to maintain.

Microsoft recently released a preview feature that allows administrators to automatically give permissions to users and environments to a specific pipeline in a specific pipeline host. For organisations that maybe use features like developer environment and environment routing, where they could make apps and want to deploy to a shared test and/or prod that is predefined, this feature is really useful. This feature is called [Default Pipeline Host](https://learn.microsoft.com/en-us/power-platform/alm/default-deployment-pipeline-rule-for-environment-groups) and one requirement is that the users need to have access to the host environment. An Entra security group is the best way to achieve this, connecting it to a either the default team or a team that contains the "Deployment Pipeline User" security role. This lowers the administration burden of ensuring people have access to the right pipeline and the enabling pipelines day 1.

## Restricting of pipelines
Default host (personal pipelines) are switched on by default for organisations. This is part of Microsoft's “ALM for all” strategy where they insist that pipelines offer better features, rather than the manual process. This is true, however some organisations may wish to restrict this feature or disable it, and instead create a different strategy around ALM.

This cannot be achieved today through configuration of the platform, but can be in other ways, such as through the creation of a pipeline or creating all environments in an organisation to a target environment in a custom host pipeline. These can then be force linked to other custom host pipelines or deleted and created separately, if, at a later date, a different strategy around ALM and pipelines is introduced.

# Pipeline Configuration
When adding environments to the Deployment Configuration App, matching the name column to the name of the Environment is generally the best practice. If you have chosen a single environment for the custom host, for an organisation spanning dozens or more environments, may want to add a suffix or prefix to an Environment Name. E.g.

<insert screenshots>

* HR - Internal HR Developer Environment 
* D365 Sales Developer Environment - SALES 

<img src="https://github.com/user-attachments/assets/b52a1e67-94f1-4c30-8870-f0b284bac9f4" width="40%" height="40%">

<img src="https://github.com/user-attachments/assets/75731baf-85fc-47e4-8d65-c277a03aabd0" width="40%" height="40%">





Naming of a pipeline should follow either the Environment name, which may indicate what the solution or application is being deployed, “D365 Sales” for example or it can be named after the application/solution and or business area deploying like “HR - Holiday Application”. The latter is for the more advanced, shared custom host with delegated deployments outlined in this section <insert link to section in delegated deployment>. For environments with either single solution or single business area, with no custom process for delegated deployment, a single pipeline named after the environment or solution will suffice.

Creating the pipeline stages for the pipeline should follow a simple convention. If the environment name contains the type of environment it is like UAT/Test/Pre-Prod etc, then that should indicate the deployment order. If it doesn’t consider prefixing this:

* UAT HR App
* Pre-Prod HR App
* Prod HR App

<img src="https://github.com/user-attachments/assets/76a0fba2-b15e-4bdb-b8d7-2de5220a91b5" width="65%" height="65%">



Prefixing makes it easier, especially with longer environment names, than a suffix, to instantly see what the environment is.

Also a numerical naming convention could increase the readability of the environments, especially if they do not include a prefix or suffix for the environment type. They should be in an ordered list, but more visibility is not a bad thing,

1. Contosso Coffee
2. Contosso Coffee UK
3. Contosso Coffee Global

<img src="https://github.com/user-attachments/assets/eb21c9b6-fdaf-41a6-a5f1-350a4beb0a48" width="65%" height="65%">


# Delegated Deployment
Power Platform Pipelines offer delegated deployments for solutions. Solutions can be deployed as a Stage Owner, so a specific user per stage (Service Account or regular user account) or a Service Principal.  These have multiple advantages:

* All solution artifacts owned by the same user/SPN
* Reduces single point of failures for deployments
* Increases security by reducing access to shared Service Accounts
* Streamlines licensing requirements for deployed artifacts
* Prevents mass updates of artifacts/connections upon people leaving the organisation
* Reduce risk by limiting security roles in downstream environments
<maybe insert more>

Comparing both Stage Owner deployments and Service Principal deployments, is important to understand which is most appropriate for your pipelines.

Stage Owner deployments have disadvantages:
* All solution artefacts are owned by a single owner, so if it’s an User Account, and not a Service Account, when they leave the organisation, all connections and apps need to be updated.
* A cloud flow needs to be setup using the Stage Owners connection, with an approval step, to approve the deployment, as well as the user updating the record in the deployment app. If you want to change the user, both of these things need to be updated by the new users.
* Does not support apps or flows with oAuth connections


SPN deployments have disadvantages:
* Flows owned by an SPN, not in the context of a Dynamics 365 application, require a Power Automate Process license, to remain compliant with the current licenses guide.
* Connections that are not compatible with an SPN, need to be shared with the SPN via the deployment, but are still connections of end users and therefore have all the same disadvantages such as users becoming deactivated or MFA expiring etc.

Choosing the right delegated deployment is important, so weigh these disadvantages against your organisation to decide on the correct approach for your teams. In enterprise organisations, you may choose a mixture of both of these,  Dynamics 365 Apps deployed with SPNs, Dataverse apps deployed with Stage Owners for example.

## Custom Delegated Deployment Designs

It is possible to create multiple Pipelines for the same set of environments, and each of these could in theory have their own flows for delegated deployment. This can enable organisations to deploy different apps as different users or SPNs, with different connections or environment variables in the deployment settings JSON. It also enables different approval mechanisms per application, so in environments that host multiple applications/solutions, can separate different extensions by a pipeline. 

This approach would be the easiest to manage and maintain the extensions if there are different needs. Users who deploy solutions could be shared only the specific pipeline they should deploy through, mitigating the risk they could deploy through the wrong pipeline with different approvers, connections or processes. 

It could be configured at a flow level to check the solution name and a switch statement to create a custom process or delegate to deploy per solution/app/area. But if more solutions are created per business area, flows and details may need to be tweaked to accommodate this. Configuring this at a Pipeline level, means multiple flows, one per pipeline, but potentially easier to manage, maintain and update should the need arise.

## Delegated Deployment Architectural Pattern for Connections with oAuth

Using a delegated deployment with a stage owner, the main issue is that the deployment type does not support oAuth connectors. While some connectors support Service Principle as a connection type, like Dataverse, not all do, like SharePoint (natively), Outlook, MS Teams etc. When deploying solutions with these connections/connectors, Stage Owner deployments are not available, so a Service Principal deployment is needed. SPN deployments require additional licenses to own flows if the flow runs in the context of a Power Platform app and not a D365 App.

To resolve this issue, it is possible to configure a Stage Owner deployment with oAuth connectors, but it requires connections to be created in the target environments by the Stage Owner ahead of a deployment and a Cloud Flow that re-writes connections during the deployment.

![image](https://github.com/user-attachments/assets/863baf48-0e59-4a30-b597-536600f98507)

When a deployment is triggered, where a connection is created/updated or an environment variable is populated, a JSON object called "Deployment JSON Settings" is created for the deployment in the pipeline. This can be found during the deployment, re-written, updated and used to deploy a solution with different settings and connections. The steps to do this at a high level are:

1. Create a solution with all the connections for all oAuth connectors required and deploy it into all target environments with the user who will be the stage owner. Doing this manually is fine and easiest. Note down all the connection ID's from each environment.
2. Setup delegated deployments with the Stage Owner.
3. Create a flow for approving the deployment.
4. Extend the flow to take the connections in the Deployment Settings JSON and change the connections ID's to be the ID's of the Stage owner in the environment the solution is deploying into.
5. Update the Deployment Settings JSON before approving the deployment.

![image](https://github.com/user-attachments/assets/d42ceee0-a730-4393-9c3a-87e89fa75dfd)


This is the only current solution to this limitation. Full details of how to create this flow can be found [here](https://www.mattcollinsjones.co.uk/single-post/change-connections-during-deployments-power-platform-pipelines) and a template to can be found [here](https://github.com/MattCollins-Jones/CloudFlowTemplates/releases/download/Flows/PowerPlatformPipelinesFlows_1_0_0_0.zip).

The above solution also works for deployments with Service Principals, where a specific connection is to be used. In this scenario, the other pre-requisite is to ensure the SPN has the connections shared in the target environments, but the rest of the solution is still required.

# Best environment and Pipeline strategy per Org size

<img src="https://github.com/user-attachments/assets/46c6d32a-399c-4834-93c8-abf1e6f5a324" width="65%" height="65%">



**Small organisations** - Organisations where you have Dev and Prod, or Dev, Test and Prod, and no extra customisation needs, Default Pipelines are a good option. The lack of additional storage required and the easy setup, makes this a good option for small organisations. Automatic creation of pipelines is likely not needed and if customisation is required, a single pipeline host should suffice in most situations.

**Medium organisations** - Organisations that need 3 or more environments, potentially with some level of customisation like delegated deployments, custom host pipelines are ideal in these situations. Single and multi custom hosts with manual creation would most likely suffice, automatic creation would be best but might not add the most value depending on the size and frequency of new environment requests and organisations. Default host pipelines could be used, but moving from small to medium, delegated deployments should be a requirement.


**Large organisations** - Large organisations will most likely require delegated deployments, may work in a federated responsibility model therefore require more control or visibility, and may need better source control that just solution files exported. GIT integration via Azure DevOps natively or via a Cloud Flow to GitHub or other source control repos, is going to be required for mission critical applications. Single or multi custom host environment, depending on the responsibility model in place and in single host, manual creation of pipelines would be acceptable, but automatic creation would be ideal. 

**Enterprise organisations** - All of the considerations for large organisations, however I would strongly recommend automating the creation of Pipelines for all environment and app requests. Furthermore, delegated deployments might want to be created and maintained by a centralised IT team, depending on size and criticality of an app. Ensuring connections never fail and being able to track changes in solutions for mission critical apps, will be key to success. These organisations may also cater to a large citizen developer/maker population, so ensuring access to pipelines day 1 of a project start, is better for everyone.



# Approvals
Coming soon.
# Native GIT integration
Coming soon.
# GitHub Integration
Coming soon.