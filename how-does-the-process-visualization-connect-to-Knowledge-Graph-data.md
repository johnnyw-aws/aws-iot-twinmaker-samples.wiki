## How does the process visualization connect to Knowledge Graph data?

Entity relationship data in TwinMaker is also modeled as properties of entities (using the `RELATIONSHIP` data type):

`<e.g. https://github.com/aws-samples/aws-iot-twinmaker-samples/blob/main/src/workspaces/cookiefactoryv2/tmdt_project/entities.json#L2708 >`

For entity relationships, the property name is used as a the "relationship name" and the value is the destination entity for the relationship. These entity-entity relationships make up the TwinMaker Knowledge Graph `<docs>` and can be queried using PartiQL through the ExecuteQuery API `<ref>`.

In this demo we configure the KG queries in the Web application `<ref>` based on what entities are selected. This enables interactions where an entity is clicked on, the connected entities are retrieved through KG, and then those entities are queried for further relevant details (such as telemetry information)

Some sample queries used by the Web application:

`<sample queries + explanations>`

For more information about PartiQL and KG queries, see `<docs>`