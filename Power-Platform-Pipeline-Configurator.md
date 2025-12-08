# Introduction

A gap in Pipelines currently is the inability to deploy flows with oAuth connectors via delegated deployments with Stage Owner configured. To work around this issue, my delegated deployment pattern detailed [here](https://github.com/MattCollins-Jones/PowerPlatformPipelinesCharonFramework/wiki/Power-Platform-Pipelines-Framework#delegated-deployment-architectural-pattern-for-connections-with-oauth) can be used by organisations. This architectural pattern can be scaled up by organisations but does require effort to setup and configure. 

To make this easier to configure and to maintain, I've created an application built on top of the Power Platform Pipelines application. This solution can be installed in your custom host pipeline environment and can be used to manage and maintain connections across multiple pipelines and environments.

# Installation

The solution can be found below:

[PipelineConnectionConfigurator_1_0_0_0.zip](https://github.com/user-attachments/files/24041856/PipelineConnectionConfigurator_1_0_0_0.zip)

This is an unmanaged solution as it's got components of a managed solution and it's designed so it can be extended to your organisations needs.

1. In the environment where your Power Platform Pipelines application is installed, navigate to make.powerapps.com and choose Solutions on the left hand navigation.
