This article describes how to connect your data into TwinMaker model. The data including static data or time series data or video data. TwinMaker has the capability to connect the data inside of AWS and the data inside of your own systems.

## Prerequisites

To work with AWS IoT TwinMaker in this tutorial, you will need:

1. An AWS Account and the necessary permissions to use IoT TwinMaker. If you already have an AWS IoT TwinMaker set up, you can proceed to the next section. Otherwise, follow the [instructions] to set up an account and configure authentication. The instructions will guide you through the necessary steps to ensure successful completion.
1. A TwinMaker workspace. If you already have an AWS IoT TwinMaker workspace set up, you can proceed to the next section. Otherwise, follow the [instructions] to create one.
1. A TwinMaker Entity. If you already have an AWS IoT TwinMaker Entity set up, you can proceed to the next section. Otherwise, follow the [instructions] to create one.

## Developer tools

This article highlights how to complete different management operations using the [AWS IoT TwinMaker Console].You can also craft these same management calls using the other tools like [AWS CLI]

* AWS IoT TwinMaker Console: A web-based interface that offers a visual representation of your IoT TwinMaker data, enabling you to manage models and build workflows.
* AWS IoT TwinMaker REST API: Allows programmatic access to the management operations of your IoT TwinMaker data using RESTful API calls.
* AWS Command Line Interface (CLI): Provides a command-line interface to interact with and manage your IoT TwinMaker data using CLI commands.

By leveraging these developer tools and interfaces, you can effectively manage models within your AWS IoT TwinMaker, enabling seamless integration and orchestration of your IoT devices and services.

## Goals

"My company want to bind our machine's sensor data into TwinMaker model. The sensor data has been stored in our own system. We also want to connect our other equipments' time series data which stored inside of Amazon into related TwinMaker model."

Let's assume you have already created the Equipment entity which named "Equipment1" and its child machine element entity named "Element1". If not please refer this [How to create my factory and equipment in TwinMaker?](https://github.com/johnnyw-aws/aws-iot-twinmaker-samples/wiki/How-to-create-my-factory-and-equipment-in-TwinMaker%3F) to create one.

In order to get your data in 3D scene or in your dashboard, you need to create Components under your entity. Components provide context and data for entities in a scene. Components can add static data, such as a list of documents or the coordinates of a geographic location. They can also have functions that connect to other systems, including systems that contain time series data such as AWS IoT SiteWise and other time-series cloud historians.

![Howto_Component_General](https://github.com/johnnyw-aws/aws-iot-twinmaker-samples/assets/48976000/e9cbd892-723d-41a5-b269-2636a0c51248)


## AWS Console


