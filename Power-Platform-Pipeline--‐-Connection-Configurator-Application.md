# Introduction

A gap in Pipelines currently is the inability to deploy flows with oAuth connectors via delegated deployments with Stage Owner configured. To work around this issue, my delegated deployment pattern detailed [here](https://github.com/MattCollins-Jones/PowerPlatformPipelinesCharonFramework/wiki/Power-Platform-Pipelines-Framework#delegated-deployment-architectural-pattern-for-connections-with-oauth) can be used by organisations. This architectural pattern can be scaled up by organisations but does require effort to setup and configure. 

To make this easier to configure and to maintain, I've created an application built on top of the Power Platform Pipelines application. This solution can be installed in your custom host pipeline environment and can be used to manage and maintain connections across multiple pipelines and environments. A flow will handle all the changes to connections per pipeline and per environment, without additional configuration each time.

# Installation

The solution can be found below:

[PipelineConnectionConfigurator_1_0_0_0.zip](https://github.com/user-attachments/files/24041856/PipelineConnectionConfigurator_1_0_0_0.zip)

This is an unmanaged solution as it's got components of a managed solution and it's designed so it can be extended to your organisations needs.

1. In the environment where your Power Platform Pipelines application is installed, navigate to make.powerapps.com and choose Solutions on the left hand navigation.
2. Select Import solution
<img width="593" height="393" alt="image" src="https://github.com/user-attachments/assets/ccbe2f5e-b99b-4aa2-8642-480d59e497b1" />

3. In the side pane dialog, choose "This Device" if you are given an option, then Browse and select the Pipeline Configurator Solution, then choose next.
<img width="317" height="600" alt="image" src="https://github.com/user-attachments/assets/53489826-a975-4538-b807-14bfdc9d296d" />

4. Follow the wizard and install the solution.

# About the Solution
The solution contains 1 Model-driven Application, 2 Flows and 3 tables (1 from the Pipelines solutions and 2 custom tables). Users can open the Model-driven application called "Pipeline Connections".

The first table is the Pipelines Connections table. This is where users can store the connections to be used by the pipelines per pipeline/environment. 
The second table is Power Platform Connectors, which is a list of all connectors in the Power Platform. The third table is from the Power Platform Pipelines solution, for deployment stages. 

There is a flow that will name Power Platform Connections and one that handles the connection remapping per pipeline/environment (deployment stage).

# Pre-configuration of the solution
The Power Platform Connectors table needs to be populated before you can use it. You can also configure this for new connectors. I have exported a list of over 1000 connectors from the Power Platform, you can find that list here:

[PowerPlatformConnectors.xlsx](https://github.com/user-attachments/files/24061490/PowerPlatformConnectors.xlsx)


Simply Navigate to the Power Platform Connectors table and choose the ellipsis (3 dots) and choose "Import from Excel". 

<img width="535" height="312" alt="image" src="https://github.com/user-attachments/assets/377dc064-cb55-4fa6-8c37-1ad5e6613f6a" />

Then choose the file from above for the "File Upload" and choose next.

<img width="410" height="529" alt="image" src="https://github.com/user-attachments/assets/c3125ad2-26f2-45cd-828f-ae25d53e3544" />

On the next screen, as your environment will be blank, just choose "Finish Import". 

<img width="418" height="535" alt="image" src="https://github.com/user-attachments/assets/e8b33814-fadb-4d87-9124-8a17da14227c" />

Monitor the import. When complete, you should have a mostly complete list of connectors, but if there are any missing, you will need to find the logical name of a connector in the Power Platform and a friendly name. 

## Configure the Flow
If you have installed the solution with the Service Account you want to deploy your solutions with, then the connections should be set. However, if you want to configure a different account to be the Service Account (Stage Owner) for delegated deployments, you need to go into the flow and update the connections for the approval steps. There are 3 throughout the flow.

* Unbound Action - Approve Deployment No Change
* Unbound Action - Approve Deployment No Change to Env Vars
* Perform an unbound action - Approve Deployment

Go into each of the above actions and update the connection reference. Replace it with either a new connection reference with the Stage Owners (Service Account) connection.

<img width="485" height="473" alt="image" src="https://github.com/user-attachments/assets/73f4f4f1-e181-4af3-9a50-c001be249779" />

<img width="475" height="449" alt="image" src="https://github.com/user-attachments/assets/d4cbea71-d87d-46e0-8c4a-b32465666858" />

Once this connection is set, the flow will take care of the connections based on what is in the app.

## Multiple Service Accounts
If you want to have different service accounts for different pipelines or environments in a pipeline, you will need to adjust the flow. This can either be done by extending the flow to your needs or duplicating the flow and using Trigger Conditions.

# Using the application

Open the application and navigate to Pipeline Connections. Click on "+ New" to add a new record.

<img width="1894" height="689" alt="image" src="https://github.com/user-attachments/assets/baac498c-edef-4514-8b5c-39af981e378e" />

<img width="793" height="386" alt="image" src="https://github.com/user-attachments/assets/74fc95a1-f7c9-40ed-8fd7-c61b52e0f689" />


**Fill in the Columns:**
* Power Platform Connector - This is a lookup with a list of the connector 
* Pipeline Stage - This is a lookup to all Pipeline Stages from your pipeline app. Once you select it, the quick view form will populate and you can ensure you have made the right selection from the lookup
* Connection ID - This is the connection in the target environment you want to deploy into. You can find it by going to the connection in the marker portal and then finding the part of the URL after the name of the connector. It will look different for each connector.

<img width="719" height="477" alt="image" src="https://github.com/user-attachments/assets/734ccf00-0151-4fe6-94e7-66e084a22dc6" />

<img width="868" height="340" alt="image" src="https://github.com/user-attachments/assets/52f10b98-cca2-4735-815c-412174f38d83" />

Save the record.

If you have configured the flow, you can now do the deployments and the flow will automatically pick the connection's you configured and deploy with those connections.

If you need to configure multiple accounts for each environment, you will need to configure the individual connections and create copies of the flow with their connections owning the approval steps. You will also need a filter condition on the trigger to only trigger for specified Pipelines. 





 
