This topic describes how tag equipment in your AWS IoT TwinMaker scene, and how to add a fixed virtual camera view for that equipment. 

## Prerequisites

Before you are able to tag or add cameras make sure you have the following prerequisites:

1. An AWS Account and the necessary permissions to use AWS IoT TwinMaker. If you already have AWS IoT TwinMaker set up, you can proceed to the next section. Otherwise, follow the [instructions](../Create-your-AWS-account) to set up an account and configure authentication.

2. You have created an AWS IoT TwinMaker workspace. For more information on workspace creation read the [workspace creation](../How-to-create-my-workspace-in-TwinMaker%3F) topic.

3. You have created a scene within your workspace. For more information on scene creation, read [Creating and editing AWS IoT TwinMaker scenes](https://docs.aws.amazon.com/iot-twinmaker/latest/guide/scenes.html) documentation.

4. You have uploaded a 3D model as a representation of the equipment you want to interact with in the scene. 

## Goals

"I want to tag equipment in my scene, and add a fixed virtual camera view for that equipment." 

Once you have placed equipment into your scene, you can use AWS IoT TwinMaker features to organized and interact with the digital twins of your machinery and equipment. 

Tags associates the data with a location. A tag is an annotation added to a specific x, y, z coordinate position of a scene. The tag connects this scene part to the knowledge graph by using an entity property. You can use a tag to configure the behavior or visual appearance of an item in the scene, such as an alarm.

Scene cameras, are virtual cameras that provide a fixed view of an element or piece of equipment in your scene. Set up scene cameras to allows your factory operators to efficiently locate and observe the status of particular piece of equipment.

For more information on scene features and editing, read the [Scene enhanced editing](https://docs.aws.amazon.com/iot-twinmaker/latest/guide/scenes-ee.html) topic in the official AWS IoT TwinMaker documentation.

## Tag your equipment 

Use the following procedure to add a fixed camera view:

1. Navigate to your scene in the [AWS IoT TwinMaker console](https://us-east-1.console.aws.amazon.com/iottwinmaker/home?region=us-east-1#/).

2. In the scene hierarchy menu, select the entity you want to tag. ![](https://raw.githubusercontent.com/wiki/johnnyw-aws/aws-iot-twinmaker-samples/Configure-tags-and-camera-views-Screens/select-element-scene.png)

3. Press the **+** button, and select the **Add tag** option.  This will apply an icon to your mouse cursor in the scene. ![](https://raw.githubusercontent.com/wiki/johnnyw-aws/aws-iot-twinmaker-samples/Configure-tags-and-camera-views-Screens/tag-option.png)

4. Mouse over the equipment or element in your scene you wish to tag and select it. This action will place a tag on the object. 

5. In the right side inspector window, configure your tag according the to the available options. ![](https://raw.githubusercontent.com/wiki/johnnyw-aws/aws-iot-twinmaker-samples/Configure-tags-and-camera-views-Screens/tag-config.png) 

6. You now have tag associated with your equipment.

## Add a fixed camera view 

Use the following procedure to add a fixed camera view:

1. Navigate to your scene in the [AWS IoT TwinMaker console](https://us-east-1.console.aws.amazon.com/iottwinmaker/home?region=us-east-1#/).

2. In the scene hierarchy menu, select the entity you want to attach the camera to. ![](https://raw.githubusercontent.com/wiki/johnnyw-aws/aws-iot-twinmaker-samples/Configure-tags-and-camera-views-Screens/select-element-scene.png)

3. Press the **+** button, and from the drop down options select Add camera from current view. To apply a camera with the current perspective to the entity. ![](https://raw.githubusercontent.com/wiki/johnnyw-aws/aws-iot-twinmaker-samples/Configure-tags-and-camera-views-Screens/camera-option.png)

4. In the inspector, you can configure your camera and adjust the following settings:
* A camera Name
* The camera position and rotation
* The camera focal length
* The zoom level
* Near and Far clipping planes
 ![](https://raw.githubusercontent.com/wiki/johnnyw-aws/aws-iot-twinmaker-samples/Configure-tags-and-camera-views-Screens/camera-option.png)

5. To access your camera after you have placed it. Select the entity you added the camera to in the hierarchy. Look for the camera name listed under the entity.

6. Once you select the placed camera from your entity, the scenes camera view will snap to the set perspective of the placed camera.

## Clean up

The following procedures to remove tags or cameras from your scene. 

### Remove tags 

1. Navigate to your scene in the [AWS IoT TwinMaker console](https://us-east-1.console.aws.amazon.com/iottwinmaker/home?region=us-east-1#/).

2. In the scene hierarchy menu, select the tag you want to remove.

3. Select the **trashcan** icon from the scene options. Pressing the **trashcan** button with an element from your scene selected, removes it from the scene.  ![](https://raw.githubusercontent.com/wiki/johnnyw-aws/aws-iot-twinmaker-samples/Configure-tags-and-camera-views-Screens/delete-tag.png)

4. Check the scene hierarchy to ensure that the tag has been removed.

### Remove camera views

1. Navigate to your scene in the [AWS IoT TwinMaker console](https://us-east-1.console.aws.amazon.com/iottwinmaker/home?region=us-east-1#/).

2. In the scene hierarchy menu, select the camera you want to remove.

3. Select the **trashcan** icon from the scene options. Pressing the **trashcan** button with an element from your scene selected, removes it from the scene.  ![](https://raw.githubusercontent.com/wiki/johnnyw-aws/aws-iot-twinmaker-samples/Configure-tags-and-camera-views-Screens/delete-camera.png)

4. Check the scene hierarchy to ensure that the camera has been removed. 