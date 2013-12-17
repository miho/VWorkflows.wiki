## What is the difference between VWorkflows-core and -fx?

**VWorkflows-Core** provides a flow/graph model with multiple edge types and an abstract skin model that does not depend on a specific ui technology. Skins are created by factories that can be nested. They define hierarchical relations which allows for easy subflow visualization.

**VWorkflows-FX** is a JavaFX based UI for the core model. It supports

- subflow visualization
- arbitrary zoom levels
- multiple visualizations of the same flow (visualizations are synced and fully editable)
- zoom dependent visualization (level of detail)
- ...

## How can I create a simple workflow?