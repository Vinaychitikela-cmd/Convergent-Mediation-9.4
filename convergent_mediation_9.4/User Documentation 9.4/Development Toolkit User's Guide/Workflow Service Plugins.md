A workflow service executes in the background of a real-time workflow and shares the same life cycle as the workflow. The workflow service has access to the MIM tree and can thereby monitor workflow execution. A workflow service can not route any data into a workflow. For general concepts, see Agent Plugins.

A workflow service is defined by inserting a class that extends the `DRWorkflowServiceInspectable` class into the code server. The server will then instantiate the class and extract the needed information about the workflow service.

The classes should be named as follows:

**Class**

**Description**

`<Workflow Service>Config`

The class holds the configuration data for the workflow service. It extends the class `DRAbstractConfigObject`.

`<Workflow Service>Insp`

This is the workflow service definition class that contains references to the configuration and executable implementations of the workflow service, as well as other information. This class must extend `DRWorkflowServiceInspectable`.

`<Workflow Service>UI`

The workflow service user interface dialog, used to collect and display the configuration data for the service. It extends the class `DRWorkflowServiceUI`.

`<Workflow Service>Exec`

This is the class responsible for the actual execution that implements the workflow service's runtime logic. The class should extend: `DRRealtimeService`.