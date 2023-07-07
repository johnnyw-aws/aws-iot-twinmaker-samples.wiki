This article describes how to connect your documents into TwinMaker model. 

## Prerequisites

To work with AWS IoT TwinMaker in this tutorial, you will need:

1. An AWS Account and the necessary permissions to use IoT TwinMaker. If you already have an AWS IoT TwinMaker set up, you can proceed to the next section. Otherwise, follow the [instructions](../Create-your-AWS-account) to set up an account and configure authentication. The instructions will guide you through the necessary steps to ensure successful completion.
1. A TwinMaker workspace. If you already have an AWS IoT TwinMaker workspace set up, you can proceed to the next section. Otherwise, follow the [instructions](./How-to-create-my-workspace-in-TwinMaker%3F) to create one.
1. A TwinMaker Entity. If you already have an AWS IoT TwinMaker Entity set up, you can proceed to the next section. Otherwise, follow the [instructions](./How-to-create-my-factory-and-equipment-in-TwinMaker%3F) to create one.
## Developer tools

This article highlights how to complete different management operations using the AWS IoT TwinMaker Console. You can also craft these same management calls using the other tools like [AWS CLI](https://aws.amazon.com/cli/)

* AWS IoT TwinMaker Console: A web-based interface that offers a visual representation of your IoT TwinMaker data, enabling you to manage models and build workflows.
* AWS Command Line Interface (CLI): Provides a command-line interface to interact with and manage your IoT TwinMaker data using CLI commands.

By leveraging these developer tools and interfaces, you can effectively manage models within your AWS IoT TwinMaker, enabling seamless integration and orchestration of your IoT devices and services.

## Goals

"My company wants to attach document links to TwinMaker model. The document will be used by our operators."

Let's assume you have already created the Equipment entity which named "Equipment1" and its child machine element entity named "Element1". If not please refer this [How to create my factory and equipment in TwinMaker?](https://github.com/johnnyw-aws/aws-iot-twinmaker-samples/wiki/How-to-create-my-factory-and-equipment-in-TwinMaker%3F) to create one.

TwinMaker service has already provided a first party component which allows you easily bring your documents into TwinMaker. It is a simple mapping of titles to URLs for documents that contain information about an entity.

## AWS Console

In this section, you'll create an Entity Component which stores time series data in it, via AWS Console.

Step 1. Log into your AWS account Console, select the workspace you owned.

Step 2. Select one of your Entities. We will use the "Element1" Entity we have created in [How to create my factory and equipment in TwinMaker?](https://github.com/johnnyw-aws/aws-iot-twinmaker-samples/wiki/How-to-create-my-factory-and-equipment-in-TwinMaker%3F) for an example. Then click "Add component" button. 
![Create_Components_SiteWise1](https://github.com/johnnyw-aws/aws-iot-twinmaker-samples/assets/48976000/c52137eb-76ad-4709-a8a6-57e267c6ad40)

Step 3. On the "Component information" page, we will use the input:
* In the name filed: "Element_Sensor_Data"
* In the "Type" drop down list, we select "com.amazon.iottwinmaker.documents".
>Once we picked the component type, the page will refresh and shows out the Document component related fields. 
* In the "Document editor"
* * In "Name" filed, fill in "Equipment_ Manual" or the value you want.
* * In "External Url" filed, fill in "http://MockLink.com" or the actual document value you want. Please note this field just accept URL format value.

![Create_Components_Documents](https://github.com/johnnyw-aws/aws-iot-twinmaker-samples/assets/48976000/2dc8ed15-828a-4112-a0ce-5036535aebca)

Step 4. (Optional) Click "Add another document" button to add more document links to the component.

Step 5. Click "Add component" button to save the component. The component will be save to the entity. The component json will look like:
```json
{
  "documents": {
    "definition": {
      "dataType": {
        "type": "MAP",
        "nestedType": {
          "type": "STRING"
        }
      },
      "isTimeSeries": false,
      "isRequiredInEntity": false,
      "isExternalId": false,
      "isStoredExternally": false,
      "isImported": false,
      "isFinal": false,
      "isInherited": false
    },
    "value": {
      "mapValue": {
        "Equipment_ Manual": {
          "stringValue": "http://MockLink.com"
        }
      }
    }
  }
}
```
## AWS CLI