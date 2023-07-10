# Prerequisite
You already have created component type that describes the properties for your equipment.  We will use component "com.example.cookiefactory.watertank" as an example in Cookie Factory v2 project.
# Data connector definition
In the component type definition, there is a section to define functions for data reader.  You will define the Lambda function for your component as dataReader function.  This will be the Lambda function getting executed when the user access properties defined in this component by using [GetPropertyValue](https://docs.aws.amazon.com/iot-twinmaker/latest/apireference/API_GetPropertyValue.html) or [GetPropertyValueHistory](https://docs.aws.amazon.com/iot-twinmaker/latest/apireference/API_GetPropertyValueHistory.html) APIs.
`"functions": {
    "dataReader": {
      "implementedBy": {
        "lambda": {
          "arn": "arn:aws:lambda:us-east-1:848667580024:function:iottwinmaker-tsUDQ-CookieFactoryDemo"
        },
        "isNative": false
      },
      "isInherited": false
    }
  }`
# Customize data connector Lambda function for your data source
For the WaterTank component, the data source is Amazon TimeStream.  If you have TimeSeries data from Amazon TimeStream, you can reuse our example data connector Lambda function and customize to your TimeStream data.
1. In `entity_query()` function, you need to modify `query_string` so it gets the right data from your TimeStream data source.
2. In component_type_query(), you need to modify query_string so it handles component type query.  For example, you can use component type query in Grafana dashboard so you don't have to configure query for each entity.

![Screenshot 2023-07-09 172444](https://github.com/johnnyw-aws/aws-iot-twinmaker-samples/assets/15680303/00ee011f-3540-4c10-84db-7ee3bdf963c0)
