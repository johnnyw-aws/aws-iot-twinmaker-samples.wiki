This article will serve as your starting point to effectively utilize TwinMaker's capabilities from creating TwinMaker workspace.

## Prerequisites

To work with AWS IoT TwinMaker in this tutorial, you will need the following prerequisite:

1. An AWS Account and the necessary permissions to use IoT TwinMaker. If you already have an AWS IoT TwinMaker set up, you can proceed to the next section. Otherwise, follow the [instructions](https://docs.aws.amazon.com/iot-twinmaker/latest/guide/set-up-aws-account.html) to set up an account and configure authentication. The instructions will guide you through the necessary steps to ensure successful completion.

## Goals
"We want to start using TwinMaker."

Your AWS Iot TwinMaker journey will start from creating a workspace. A workspace is a top-level container for your digital twin application. You create a logical set of entities, components, scene assets, and other resources for your digital twin inside this workspace. It also serves as a security boundary to manage access to the digital twin application and the resources it contains. Each workspace is linked to the Amazon S3 bucket where your workspace data is stored. You use IAM roles to restrict access to your workspace.

A workspace can contain multiple components, entities, scenes and resources. A component type, entity, scene or resource exists only within one workspace.

See also [TwinMaker instruction](https://docs.aws.amazon.com/iot-twinmaker/latest/guide/what-is-twinmaker.html) for more information about TwinMaker and TwinMaker workspace concept.

## How to create workspace

Option 1: If you have not done so already, you can choose to follow the instructions provided in [CookieFactoryV2](https://github.com/aws-samples/aws-iot-twinmaker-samples/tree/main/src/workspaces/cookiefactoryv2). Once you have completed the instructions, a TwinMaker workspace will be created during the process.

Option 2: Alternatively, you have the option to follow the AWS User Guide titled ["Create a workspace"](https://docs.aws.amazon.com/iot-twinmaker/latest/guide/twinmaker-gs-workspace.html) to create your TwinMaker workspace.

## How to clean up
* For Option 1: 
  * To clean up CookieFactoryV2 resources, please follow the clean up instructions provided in [CookieFactoryV2](https://github.com/aws-samples/aws-iot-twinmaker-samples/tree/main/src/workspaces/cookiefactoryv2).

* For Option 2: 
  * Log into AWS Console
  * On left side panel, select "Workspaces"
  * Select the workspace you created earlier
  * Ensure all the resources inside of the workspace removed
  * Click "Delete"
  * In pop-up field, confirm deletion by typing in "Delete"