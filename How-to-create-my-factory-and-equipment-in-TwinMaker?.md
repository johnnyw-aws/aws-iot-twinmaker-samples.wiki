This article describes how to manage the models in your TwinMaker instance. Management operations include create, update, and deletion of models.

## Prerequisites

To work with AWS IoT TwinMaker in this tutorial, you will need:

1. An AWS Account and the necessary permissions to use IoT TwinMaker. If you already have an AWS IoT TwinMaker set up, you can proceed to the next section. Otherwise, follow the [instructions] to set up an account and configure authentication. The instructions will guide you through the necessary steps to ensure successful completion.
1. A TwinMaker workspace. If you already have an AWS IoT TwinMaker workspace set up, you can proceed to the next section. Otherwise, follow the [instructions] to create one.

## Developer tools

This article highlights how to complete different management operations using the [AWS IoT TwinMaker Console].You can also craft these same management calls using the other tools like [AWS CLI]

* AWS IoT TwinMaker Console: A web-based interface that offers a visual representation of your IoT TwinMaker data, enabling you to manage models and build workflows.
* AWS IoT TwinMaker REST API: Allows programmatic access to the management operations of your IoT TwinMaker data using RESTful API calls.
* AWS Command Line Interface (CLI): Provides a command-line interface to interact with and manage your IoT TwinMaker data using CLI commands.

By leveraging these developer tools and interfaces, you can effectively manage models within your AWS IoT TwinMaker, enabling seamless integration and orchestration of your IoT devices and services.

## Goals

"My company have a factory and our own machines which is different with CookieFactory. We want to build our models inside of TwinMaker to do a virtual replica for that."

Entities are digital representations of the elements in a digital twin that capture the capabilities of that element. This element can be a piece of physical equipment, a concept, or a process. Entities have components associated with them. These components provide data and context for the associated entity.

With AWS IoT TwinMaker, you can organize entities into custom hierarchies for more efficient management. The default view of the entity and component system is hierarchical.

Let's assume you have one Factory named "MyFactory", the factory have two floors, and on the first floor you have a room named "Room1". Inside of the Room1 there is an equipment named "Equipment1". The Equipment1 has one machine element named "Element1". We will create Entities for them in following steps.

## AWS Console

In this section, you'll set up models inside of TwinMaker that will represent the your buildings and devices via AWS Console.


Step 1. Log into your AWS account Console, select the workspace you owned.

Step 2. Select the "Entities" under "Workspaces" in the left navigation trees. On the page shows up in the right side, select the "Create" button and select the "Create entity" from the drop down list.

![](https://raw.githubusercontent.com/wiki/johnnyw-aws/aws-iot-twinmaker-samples/How-to-create-Entity-Component-for-my-factory-equipment/CreateFactory.png)

Step 3. Fill in the information In the **Create entity** window. Here is the information you want to fill here:

* Name: The Entity Name, here we fill "MyFactory"
* Unique entity ID: <TBD>, This filed is optional.
* Description: The description for your Entity. This filed is optional.
* Tags: The [AWS Tags] you want to attach to the entity. Click "Add new tag" if you want to add tags on the entity, and click "Remove" button if you want to remove it. This filed is optional.

After finished the filling, click "Create entity" and your entity will be created.

![](https://raw.githubusercontent.com/wiki/johnnyw-aws/aws-iot-twinmaker-samples/How-to-create-Entity-Component-for-my-factory-equipment/CreateFactory_1.png)

Step 4. Create child Entities for the factory, including the building floors, rooms and equipments. From the Entity list, select the "MyFactory" and Click "Create child entity" button, **Create child entity** window will show up. The only difference between this page and the create entity page is here is one additional //Entity parent //row. You can choice the parent entity for this child entity in there. By default it is the parent entity you selected before.

We will create the entities using the following relationship: 

![](https://raw.githubusercontent.com/wiki/johnnyw-aws/aws-iot-twinmaker-samples/How-to-create-Entity-Component-for-my-factory-equipment/HowTo_Entity_Relationship.jpg)

After the child entities creation in TwinMaker, the Entities list will looks like:

![](https://raw.githubusercontent.com/wiki/johnnyw-aws/aws-iot-twinmaker-samples/How-to-create-Entity-Component-for-my-factory-equipment/Create_ChildEntity.png)

After the progress is done, we have the building and equipments modeled inside of TwinMaker. We will use the following phase to show how to bind the report data/sensor time series data/video data into these entities.

`<Create Entity with external ID part.>`


## AWS CLI
You can use AWS TwinMaker [create-entity](http://docs.aws.amazon.com/cli/latest/reference/iottwinmaker/create-entity.html) to create the entities. 

Here we are using CookieFactoryV2 workspace as the example TwinMaker workspace, you could replace it into your own workspace Id. In this example, you could create the "MyFactory" entity by running the following command:

`aws iottwinmaker create-entity --workspace-id CookieFactoryV2 --entity-name MyFactory --description '' --tags Key=Factory,Value=MyFactory`

To create the child entities, you could use the example of:

`aws iottwinmaker create-entity --workspace-id CookieFactoryV2 --entity-name Floor1 --parent-entity-id <Parent Entity Id>`

In order to get the parent entity ID, please use the AWS console, or use the list-entities CLI.

<TODO Add the list-entities part; Add external ID >
 
