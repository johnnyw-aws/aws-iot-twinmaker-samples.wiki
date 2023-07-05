This article describes how to connect your data into TwinMaker model. In this article we focus on the how to connect the time series data you stored in SiteWise in to Twinmaker.

## Prerequisites

To work with AWS IoT TwinMaker in this tutorial, you will need:

1. An AWS Account and the necessary permissions to use IoT TwinMaker. If you already have an AWS IoT TwinMaker set up, you can proceed to the next section. Otherwise, follow the [instructions] to set up an account and configure authentication. The instructions will guide you through the necessary steps to ensure successful completion.
1. A TwinMaker workspace. If you already have an AWS IoT TwinMaker workspace set up, you can proceed to the next section. Otherwise, follow the [instructions] to create one.
1. A TwinMaker Entity. If you already have an AWS IoT TwinMaker Entity set up, you can proceed to the next section. Otherwise, follow the [instructions] to create one.
1. An AWS SiteWise Asset. If you already have an AWS IoT TwinMaker Entity created, you can proceed to the next section. Otherwise, you can go to your SiteWise console home page, and click the "Create demo" button on the page. It will generate demo SiteWise asset model and asset for you.

## Developer tools

This article highlights how to complete different management operations using the [AWS IoT TwinMaker Console].You can also craft these same management calls using the other tools like [AWS CLI]

* AWS IoT TwinMaker Console: A web-based interface that offers a visual representation of your IoT TwinMaker data, enabling you to manage models and build workflows.
* AWS IoT TwinMaker REST API: Allows programmatic access to the management operations of your IoT TwinMaker data using RESTful API calls.
* AWS Command Line Interface (CLI): Provides a command-line interface to interact with and manage your IoT TwinMaker data using CLI commands.

By leveraging these developer tools and interfaces, you can effectively manage models within your AWS IoT TwinMaker, enabling seamless integration and orchestration of your IoT devices and services.

## Goals

"My company is using AWS SiteWise to store our time series data. We want to combine these data with TwinMaker in order to easily view them in our 3D scene."

Let's assume you have already created the Equipment entity which named "Equipment1" and its child machine element entity named "Element1". If not please refer this [How to create my factory and equipment in TwinMaker?](https://github.com/johnnyw-aws/aws-iot-twinmaker-samples/wiki/How-to-create-my-factory-and-equipment-in-TwinMaker%3F) to create one.

TwinMaker service has already provided a first party component which allows you easily combine your SiteWise data with TwinMaker. 

## AWS Console

In this section, you'll create an Entity Component which stores time series data in it, via AWS Console.

Step 1. Log into your AWS account Console, select the workspace you owned.

Step 2. Select one of your Entities. We will use the "Element1" Entity we have created in [How to create my factory and equipment in TwinMaker?](https://github.com/johnnyw-aws/aws-iot-twinmaker-samples/wiki/How-to-create-my-factory-and-equipment-in-TwinMaker%3F) for an example. Then click "Add component" button. 
![Create_Components_SiteWise1](https://github.com/johnnyw-aws/aws-iot-twinmaker-samples/assets/48976000/c52137eb-76ad-4709-a8a6-57e267c6ad40)

Step 3. On the "Component information" page, we will use the input:
* In the name filed: "Element_Sensor_Data"
* In the "Type" drop down list, we select "com.amazon.iotsitewise.connector".
![Create_Components_SiteWise_Create](https://github.com/johnnyw-aws/aws-iot-twinmaker-samples/assets/48976000/167657b0-4534-4b2e-8625-47a24aa200c9)
>Once we picked the component type, the page will refresh and shows out the SiteWise component related fields. 
* In the "Asset Model" drop down list, we select "Demo Turbine Asset Model", which was generated in the "Prerequisites" Step 4. If you have your own SiteWise asset model, select the model you want to use here.
* Once when the Asset model been selected, TwinMaker will automatically filter out all Assets generated from this Model. In the "Asset" drop down list, we could pick up the asset we want to combine with our TwinMaker Entity. Here we use "Demo Turbine Asset 1" asset, which was generated in the "Prerequisites" Step 4. If you have your own SiteWise asset, select the asset you want to use here.
![Create_Components_SiteWise2](https://github.com/johnnyw-aws/aws-iot-twinmaker-samples/assets/48976000/7c332c81-de92-43e0-b1c7-2ca9192a74e0)

Step 4. After the asset been selected, this component will query SiteWise service automatically and pull all the asset's properties. You could review the properties on the page to check whether it is your target asset.
![Create_Components_SiteWise3](https://github.com/johnnyw-aws/aws-iot-twinmaker-samples/assets/48976000/7e617a5f-1314-48fe-81ef-bed98a6c5ca3)

Step 5. Click "Add component" button to save the component. The component will be save to the entity. The component json will look like:
```json
{
  "sitewiseAssetId": {
    "definition": {
      "dataType": {
        "type": "STRING"
      },
      "isTimeSeries": false,
      "isRequiredInEntity": true,
      "isExternalId": true,
      "isStoredExternally": false,
      "isImported": false,
      "isFinal": false,
      "isInherited": false
    },
    "value": {
      "stringValue": "<sitewiseAssetId>"
    }
  },
  "sitewiseAssetModelId": {
    "definition": {
      "dataType": {
        "type": "STRING"
      },
      "isTimeSeries": false,
      "isRequiredInEntity": false,
      "isExternalId": false,
      "isStoredExternally": false,
      "isImported": false,
      "isFinal": true,
      "isInherited": false
    },
    "value": {
      "stringValue": "<sitewiseAssetModelId>"
    }
  }
}
```
## AWS CLI