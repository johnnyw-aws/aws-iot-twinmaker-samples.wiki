## Prerequisites

To work with AWS IoT TwinMaker in this tutorial, you will need the following prerequisites:

1. An AWS Account and the necessary permissions to use AWS IoT TwinMaker. If you already have an AWS IoT TwinMaker set up, you can proceed to the next section. Otherwise, follow the [instructions](https://docs.aws.amazon.com/iot-twinmaker/latest/guide/set-up-aws-account.html) to set up an account and configure authentication. The instructions will guide you through the necessary steps to ensure successful completion.
1. A TwinMaker workspace. If you already have an AWS IoT TwinMaker workspace set up, you can proceed to the next section. Otherwise, follow the [instructions](./How-to-create-my-workspace-in-TwinMaker%3F) to create one.
1. A TwinMaker Entity. If you already have an AWS IoT TwinMaker Entity set up, you can proceed to the next section. Otherwise, follow the [instructions](./How-to-create-my-factory-and-equipment-in-TwinMaker%3F) to create one.

## Developer tools

This article highlights how to complete different management operations using the AWS IoT TwinMaker Console. You can also craft these same management calls using the other tools like [AWS CLI](https://aws.amazon.com/cli/)

* AWS IoT TwinMaker Console: A web-based interface that offers a visual representation of your IoT TwinMaker data, enabling you to manage models and build workflows.
* AWS Command Line Interface (CLI): Provides a command-line interface to interact with and manage your IoT TwinMaker data using CLI commands.

By leveraging these developer tools and interfaces, you can effectively manage models within your AWS IoT TwinMaker, enabling seamless integration and orchestration of your IoT devices and services.

## Goals
"My company is seeking to update the existing component type in our AWS IoT TwinMaker solution. The current component type has become outdated, and we need to add a new property to enhance its functionality."

## AWS Console
### Add a new property to an existing component type
Before adding a new property to an existing component type, you need to remove any existing instantiation of this component type.  This scenario addresses the use case that a new property (e.g. sensor reading) has come online from the same data source associated with this component type.

Step1: Select “View component details” under “Actions”. 
![Screenshot 2023-07-06 155407(1)](https://github.com/johnnyw-aws/aws-iot-twinmaker-samples/assets/15680303/6fda7c4c-dee6-4880-9108-f390f48fe407)
Step2: Select “Delete” on the upper right corner on the component information page.  Confirm delete when asked.
![Screenshot 2023-07-06 155659(1)](https://github.com/johnnyw-aws/aws-iot-twinmaker-samples/assets/15680303/5583fd47-08a0-43c5-a3e4-eb61bf84c04f)
Step3: Go to “Component types” page and select component type “com.example.cookiefactory.watertank”. 
![Screenshot 2023-07-06 160009(1)](https://github.com/johnnyw-aws/aws-iot-twinmaker-samples/assets/15680303/335f5036-a914-4c60-a87c-66a42a387116)
Step 4: Select “Edit” on the top right corner.  Add new property “valvePosition” to the component type as the new property.
![Screenshot 2023-07-08 170346(1)](https://github.com/johnnyw-aws/aws-iot-twinmaker-samples/assets/15680303/67c6bc2a-c034-4c95-a41e-76887679d2ac)
Step5: Click “Save” and you will see a message banner that component is updated successfully.
![Screenshot 2023-07-08 170609(1)](https://github.com/johnnyw-aws/aws-iot-twinmaker-samples/assets/15680303/bf291fdd-cc0f-47be-878d-3858840413d8)
Step6: Go to Entities page and select WaterTank entity.  Click “Associated entities” tab to get EntityId for WaterTank which is required to add updated component.
![Screenshot 2023-07-08 171709(1)](https://github.com/johnnyw-aws/aws-iot-twinmaker-samples/assets/15680303/60fdfed7-c58e-46da-8b0a-8680dc301e5f)
Step7: Click on “Add component” to add updated component type for WaterTank so the new property will be added for this entity.  Select “com.example.cookiefactory.watertank” as the component type, paste EntityId for WaterTank in the “telemetryAssetid” field, and add component type name “WaterTank” as the “telemetryAssetType”.  The newly added property “valvePosition” is already here.
![Screenshot 2023-07-08 171819(1)](https://github.com/johnnyw-aws/aws-iot-twinmaker-samples/assets/15680303/82d350ce-685f-4dbe-ba3d-0fe0cd1bc770)
Step8: Now, you have successfully added a new property “valvePosition” to WaterTank entity.  Before using the new property, please ensure the data connector for this component handles the new data stream that connected to the property so data will start flow to the entity.

## AWS CLI
* Remove existing component from Entities

You can use AWS TwinMaker [update-entity](https://docs.aws.amazon.com/cli/latest/reference/iottwinmaker/update-entity.html) to delete the component from Entity. 
Here we are using CookieFactoryV2 workspace as the example TwinMaker workspace, you could replace it into your own workspace Id.
```shell
aws iottwinmaker update-entity --workspace-id CookieFactoryV2 --entity-id <YourTargetEntityID> --component-updates '{
   "WaterTank": {
      "updateType": "DELETE"
   }
}'
```
* Update component type

You can use AWS TwinMaker [update-component-type](https://docs.aws.amazon.com/cli/latest/reference/iottwinmaker/update-component-type.html) to update your component type.
```shell
aws iottwinmaker update-component-type --workspace-id CookieFactoryV2 --component-type-id com.example.cookiefactory.watertank --property-definitions '{
        "flowRate1": {
            "dataType": {
                "type": "DOUBLE"
            },
            "isExternalId": false,
            "isRequiredInEntity": false,
            "isStoredExternally": true,
            "isTimeSeries": true
        },
        "flowrate2": {
            "dataType": {
                "type": "DOUBLE"
            },
            "isExternalId": false,
            "isRequiredInEntity": false,
            "isStoredExternally": true,
            "isTimeSeries": true
        },
        "tankVolume1": {
            "dataType": {
                "type": "DOUBLE"
            },
            "isExternalId": false,
            "isRequiredInEntity": false,
            "isStoredExternally": true,
            "isTimeSeries": true
        },
        "tankVolume2": {
            "dataType": {
                "type": "DOUBLE"
            },
            "isExternalId": false,
            "isRequiredInEntity": false,
            "isStoredExternally": true,
            "isTimeSeries": true
        },
        "telemetryAssetId": {
            "dataType": {
                "type": "STRING"
            },
            "isExternalId": true,
            "isRequiredInEntity": true,
            "isStoredExternally": false,
            "isTimeSeries": false
        },
        "telemetryAssetType": {
            "dataType": {
                "type": "STRING"
            },
            "isExternalId": false,
            "isRequiredInEntity": true,
            "isStoredExternally": false,
            "isTimeSeries": false
        },
        "valvePosition": {
            "dataType": {
                "type": "DOUBLE"
            },
            "isExternalId": false,
            "isRequiredInEntity": false,
            "isStoredExternally": true,
            "isTimeSeries": true
        }
    }'
```

## Goals
"My company is seeking to add one more property on our existing Entity."

## AWS Console

### Add a new static key-value pair property
In this example, you can add new property that is static key-value pair into an existing entity.

Step 1: Go to Entities page, select the entity and component that you want to add the new property.  Watertank entity is selected in this example. 
![Screenshot 2023-07-06 151319(1)](https://github.com/johnnyw-aws/aws-iot-twinmaker-samples/assets/15680303/9170f77f-498d-45ed-a7dd-e3eb9aee4682)
Step 2: See “Add component” button at top right of the screen.  "Add component" modal will pop up, add name and select "com.amazon.iottwinmaker.parameters" component type.

Step 3: Click on “Add property” to add the new property “manufacturer” to capture the new key-value pair property for WaterTank entity.
![Screenshot 2023-07-06 151832(1)](https://github.com/johnnyw-aws/aws-iot-twinmaker-samples/assets/15680303/a306338d-5f14-417f-be60-53e642538469)
Step 4: Click on “Add component” to complete the action.  You will see new component “manufacturer_info” state transition from “CREATING” to “ACTIVE”.
![Screenshot 2023-07-06 152940(1)](https://github.com/johnnyw-aws/aws-iot-twinmaker-samples/assets/15680303/7f18a3fc-4cf5-4460-9994-9a56f5cc32c3)

## AWS CLI
You can use AWS TwinMaker [update-entity](https://docs.aws.amazon.com/cli/latest/reference/iottwinmaker/update-entity.html) to add your component.

For examples of how to create a parameter component, please refer to this [cli](https://github.com/johnnyw-aws/aws-iot-twinmaker-samples/wiki/How-to-connect-my-data-to-TwinMaker-in-general%3F#aws-cli) example.

You can also use AWS TwinMaker [update-entity](https://docs.aws.amazon.com/cli/latest/reference/iottwinmaker/update-entity.html) to update your component. Here is an example 

```shell
aws iottwinmaker update-entity --workspace-id CookieFactoryV2 --entity-id <YourTargetEntityID > --component-updates '{
        "manufacturer_info": {
            "updateType": "UPDATE",
            "description": "",
            "propertyUpdates": {
                "<Target Key Name>": {
                    "value": {
                        "stringValue": "<Target Value Name>"
                    },
                    "definition": {
                        "dataType": {
                            "type": "STRING"
                        },
                        "isExternalId": false,
                        "isRequiredInEntity": true,
                        "isStoredExternally": false,
                        "isTimeSeries": false
                    },
                    "updateType": "CREATE"
                }
            },
            "componentTypeId": "com.amazon.iottwinmaker.parameters"
        }
}'
```

## Clean up
If you would like to delete the component from your entity, please follow the steps below:

### AWS Console
1. Log into your AWS account Console and select the workspace that you own.

1. In the left navigation tree, locate and select the entity your component belongs to. Then select the target component on the right page.

1. Click "Actions" dropdown list on the top right, select "View component details" button.

1. On the component detail page, click on the "Delete" button located at the top right corner to remove the component from Entity.

### AWS CLI
You can use AWS TwinMaker [update-entity](https://docs.aws.amazon.com/cli/latest/reference/iottwinmaker/update-entity.html) to delete the component from Entity. 

In your terminal type the following command: 
```shell
aws iottwinmaker update-entity --workspace-id CookieFactoryV2 --entity-id <YourTargetEntityID> --component-updates '{
   "<Your Target Component Name>": {
      "updateType": "DELETE"
   }
}'
``` 

In the above example, we are using CookieFactoryV2 workspace as the example TwinMaker workspace, you could replace the workspace Id `CookieFactoryV21 with your own workspace Id.