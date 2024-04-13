CPITracker is an integration flow that you must configure and deploy in your own SAP Cloud Integration tenant. To do so, start by downloading the ZIP archive located in the root of the GitHub repository. This archive contains the latest version of CPITracker.

To import the integration flow, log on to SAP Cloud Integration and go through the following steps:

1. Go to the package you wish to install CPITracker in
2. Switch to edit mode
3. Go to the "Artifacts" tab
4. Click the "Add" button and select "Integration Flow" in the list of options
5. Select the "Upload" radio button then click the "Browse" button and locate the CPITracker ZIP archive on your computer
6. Click the "Add" button

At this point, the CPITracker integration flow has been imported and is ready for you to explore.

To start detecting updates in your tenant, you need to deploy CPITracker as well. Before you can do that, the following three externalized parameters must be configured:

| Parameter                | Description                                                       |
|--------------------------|-------------------------------------------------------------------|
| `DATA_STORE_NAME`        | The name of the data store CPITracker uses for persistence.       |
| `SCHEDULE`               | How often CPITracker should run.                                  |
| `UPDATE_HANDLER_ADDRESS` | The ProcessDirect address of the update handler integration flow. |

All three parameters have default values. The default value of `DATA_STORE_NAME` is probably fine to leave in place. The default value of `UPDATE_HANDLER_ADDRESS` is primarily intended as an example address. The default value of `SCHEDULE` is Run Once, which is almost certainly not what you want. For a discussion on how often to run CPITracker, please see the [[FAQ|FAQ]].

Please also keep in mind that an update handler integration flow has to be in place before deploying CPITracker. To learn more about how to create an update handler, please see [[this page|Creating-an-update-handler]].