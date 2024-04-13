# Creating an update handler

What do you want to do with the updates discovered by CPITracker? Some users might want to post them to Slack or Microsoft Teams. Others to log them in a spreadsheet. Others still to send out an email. The possibilities are many and varied and that is exactly why CPITracker does not try to anticipate them all.

Instead, CPITracker hands all detected updates off to an update handler integration flow. This integration flow does not ship with CPITracker; it is developed by you. In it, you implement your particular logic for consuming CPITracker updates, whatever that might be. This gives you the flexibility to do exactly what you want with the updates while keeping the complexity of CPITracker down.

CPITracker and the update handler use the ProcessDirect adapter to communicate. In fact, the only thing that is required of your update handler integration flow is that it has a ProcessDirect sender channel. CPITracker must be configured with the address of this channel via the externalized parameter `UPDATE_HANDLER_ADDRESS`.

ProcessDirect communication is synchronous, but you do not have to return anything from your update handler integration flow (CPITracker does not process the update handler response).

## The updates XML format

When CPITracker calls your update handler via ProcessDirect, it passes along an XML payload containing at least one update. Here is an example:

```xml
<updates>
  <discovered>2024-03-29T10:00:01.877Z</discovered>
  <update>
    <characteristic>sap-cloud-integration.runtime.version</characteristic>
    <characteristic-readable>The SAP Cloud Integration runtime version number</characteristic-readable>
    <previous-value>6.50.7</previous-value>
    <current-value>6.50.10</current-value>
  </update>
</updates>
```

This sample update informs you that the SAP Cloud Integration runtime version has changed and when CPITracker discovered this fact (the actual software update on your tenant happened some time earlier).

CPITracker validates the payload before passing it to your update handler. The schema (`update-handler/updates.xsd`) is available in the repository. Please note that:

* The date and time in the `discovered` element is in the UTC time zone
* The document always contains at least one `update` element

## Testing your update handler

To test your update handler integration flow, set up a separate integration flow with a receiver ProcessDirect channel configured with the address of your update handler's ProcessDirect sender channel. The repository contains a sample updates XML document (`update-handler/sample-updates.xml`) that you can pass to your update handler for testing purposes. The document contains three actual updates from April, 2024.