This topic describes how you add 3D assets and manage in your AWS IoT TwinMaker workspace. 

## Prerequisites
Before you are able to upload any supported file type into TwinMaker make sure you have the following prerequisites:

1. An AWS Account and the necessary permissions to use AWS IoT TwinMaker. If you already have AWS IoT TwinMaker set up, you can proceed to the next section. Otherwise, follow the [instructions](../Create-your-AWS-account) to set up an account and configure authentication.

2. You have created an AWS IoT TwinMaker workspace. For more information on workspace creation, read the [workspace creation](../How-to-create-my-workspace-in-TwinMaker%3F) topic.

3. You have created a scene within your workspace. For more information on scene creation, read [Creating and editing AWS IoT TwinMaker scenes](https://docs.aws.amazon.com/iot-twinmaker/latest/guide/scenes.html). 

## Goals
"I want to upload my environment or a model of my equipment into AWS IoT T TwinMaker."

Once you have a  AWS IoT TwinMaker workspace and scene configured, you can use  AWS IoT TwinMaker's resource library to upload and organize 3d assets. Currently the supported the following 3D file formats: GLB and GLTF.

Additionally, you have a Matterport environment AWS IoT TwinMaker supports Matterport integration. The integration allows you to import your Matterport digital twin into your TwinMaker scene

## Uploading 3D assets
The following steps show you how to upload assets to the [AWS IoT TwinMaker console](https://us-east-1.console.aws.amazon.com/iottwinmaker/home?region=us-east-1#/): 

1. Login into your AWS account. 

2. Open the [AWS IoT TwinMaker console](https://us-east-1.console.aws.amazon.com/iottwinmaker/home?region=us-east-1#/). 

3. Navigate to your workspace, or create a new one. For more information on creating a workspace, read the [workspace creation](../How-to-create-my-workspace-in-TwinMaker%3F) topic. 

4. Using the left navigation menu in the console, find the **Resource library** option and select it. ![](https://raw.githubusercontent.com/wiki/johnnyw-aws/aws-iot-twinmaker-samples/Manage-3D-Assets-Screens/find-rm-step-4.png)

5. Press the **Add resources** button, then press the **Choose file** button. Now you can select files from your local machine and upload them to your workspace's resource library. ![](https://raw.githubusercontent.com/wiki/johnnyw-aws/aws-iot-twinmaker-samples/Manage-3D-Assets-Screens/upload-r-step-5.png)

6. Now any 3D uploaded, should appear in your resource library and be ready for use in your workspace.  
## Importing a Matterport digital twin
AWS IoT TwinMaker supports Matterport integration, allowing you to import your Matterport digital twins into your AWS IoT TwinMaker scenes. Your Matterport digital twin can serve as an environment in your AWS IoT TwinMaker scene. 
Read the official documentation [AWS IoT TwinMaker Matterport integration](https://docs.aws.amazon.com/iot-twinmaker/latest/guide/tm-matterport-integration.html), to learn how to integrate your Matterport digital twin into an AWS IoT TwinMaker scene.  

## Clean up
The following steps show you how to remove assets from workspace. 

1. Login into your AWS account. 

2. Open the [AWS IoT TwinMaker console](https://us-east-1.console.aws.amazon.com/iottwinmaker/home?region=us-east-1#/). 

3. Navigate to the workspace that has the 3D assets you want to remove. 

4. Open the resource library with the left navigation menu. 

5. On the resource library page press the **delete** button. ![](https://raw.githubusercontent.com/wiki/johnnyw-aws/aws-iot-twinmaker-samples/Manage-3D-Assets-Screens/delete-step.png)

6. In the delete window, type out the name of the resource you wish to remove. When ready, press **okay** to remove the resource.  

7. Your 3D model file should now be removed. 