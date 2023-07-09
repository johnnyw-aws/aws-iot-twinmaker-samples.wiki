# Prerequisite
You already have a workspace and entities created for your digital twin.  We will walk through different scenarios that you will can add a new property to the digital twin.

# Add a new property to an existing component type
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

# Add a new static key-value pair property
In this example, you can add new property that is static key-value pair into an existing entity.
Step 1: Go to Entities page, select the entity and component that you want to add the new property.  Watertank entity is selected in this example. 
![Screenshot 2023-07-06 151319(1)](https://github.com/johnnyw-aws/aws-iot-twinmaker-samples/assets/15680303/9170f77f-498d-45ed-a7dd-e3eb9aee4682)
Step 2: See “Add component” button at top right of the screen.  "Add component" modal will pop up, add name and select "com.amazon.iottwinmaker.parameters" component type.
Step 3: Click on “Add property” to add the new property “manufacturer” to capture the new key-value pair property for WaterTank entity.
![Screenshot 2023-07-06 151832(1)](https://github.com/johnnyw-aws/aws-iot-twinmaker-samples/assets/15680303/a306338d-5f14-417f-be60-53e642538469)
Step 4: Click on “Add component” to complete the action.  You will see new component “manufacturer_info” state transition from “CREATING” to “ACTIVE”.
![Screenshot 2023-07-06 152940(1)](https://github.com/johnnyw-aws/aws-iot-twinmaker-samples/assets/15680303/7f18a3fc-4cf5-4460-9994-9a56f5cc32c3)