## What is the difference between VWorkflows-core and -fx?

**VWorkflows-Core** provides a flow/graph model with multiple edge types and an abstract skin model that does not depend on a specific ui technology. Skins are created by factories that can be nested. They define hierarchical relations which allows for easy subflow visualization.

**VWorkflows-FX** is a JavaFX based UI for the core model. It supports

- subflow visualization
- arbitrary zoom levels
- multiple visualizations of the same flow (visualizations are synced and fully editable)
- zoom dependent visualization (level of detail)
- ...

## How can I create a simple workflow?

    // create a new flow object
    VFlow flow = FlowFactory.newFlow();

    // add two nodes to the flow
    VNode n1 = flow.newNode();
    VNode n2 = flow.newNode();

    // create input and output connectors of type "default-type"
    Connector inN1 = n1.addInput("default-type")
    Connector outN1 = n1.addOutput("default-type")
    Connector inN2 = n2.addInput("default-type")
    Connector outN2 = n2.addOutput("default-type")

    // create connections
    flow.connect(outN1, inN2)

