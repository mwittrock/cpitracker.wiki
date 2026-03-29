# CPITracker Frequently Asked Questions

## Does the original CPITracker Twitter feed still exist?

Yes, [the feed](https://twitter.com/cpitracker) still exists, but only as a historical record; it is no longer being updated.

## Is the CPITracker integration flow in GitHub the same one that ran the Twitter feed?

By and large, yes. The old version did not have a separate update handler and there was additional code in there to generate the contents of the tweets. Also, the new version has been tidied up somewhat. But the core functionality is exactly the same.

## Which SAP Cloud Integration characteristics does CPITracker track?

Right now the following characteristics are tracked:

* The Apache Camel version
* The Groovy version of the 1.x Script step
* The Groovy version of the 2.x Script step
* The JavaScript engine version
* The SAP Cloud Integration version number (currently only on Neo)
* The SAP Cloud Integration runtime version number (currently only on Cloud Foundry)
* The Java runtime version
* The Java runtime vendor
* The Java Virtual Machine version
* The Java Virtual Machine vendor
* The XSLT processor
* The XSLT processor version
* The XSLT processor vendor
* The supported XSLT version

## Does CPITracker run on both Neo and Cloud Foundry?

Yes. There is one difference between the two environments, though. Currently, the SAP Cloud Integration version number is only trackable in the Neo environment and the SAP Cloud Integration runtime version number is only trackable in the Cloud Foundry environment. For more detail on this, please refer to the comments in the `addCloudIntegrationCharacteristics` method in the `CPITracker.groovy` script in the integration flow.

## How often should CPITracker run?

Your tenant gets one monthly upgrade and might possibly also receive minor upgrades during the month. Updates detected by CPITracker are, in other words, quite rare, so there is really no need to run CPITracker very frequently. Once a day seems like a good compromise between not wasting CPU cycles and being notified of updates in a timely manner. But ultimately it's up to you.

There is one upper limit, though: The values of the tracked characteristics are saved in a data store between runs of CPITracker. The expiration period of the data store is set to 180 days, which is the maximum value currently allowed. This means that if CPITracker runs less frequently than every 180 days, its data store will have been deleted in the period between runs. In this case, CPITracker creates a new data store entry containing the current characteristics every time it runs and therefore never detects any updates.

## Is CPITracker free?

Yes, CPITracker is free in both senses of the word. It is free in the sense that the cost to acquire the software is zero. It is also free in the sense that you are allowed to modify the software. The latter freedom is granted by the [MIT License](https://opensource.org/license/mit/), the open source license that CPITracker is licensed under

## Will running CPITracker impact my SAP Cloud Integration message metering?

The only outbound communication CPITracker does is calling the configured update handler integration flow when updates are detected. This communication takes place via the ProcessDirect adapter, which is - quoting from [SAP Note 2942344](https://me.sap.com/notes/2942344) - “not considered towards message count”. So the CPITracker integration flow will not run up your message count, regardless of how often you schedule it to run.

If your update handler integration flow does any outbound communication, like calling an API, this _will_ add to your message count. However, since updates occur quite rarely, the impact on your message metering will very likely be negligible. You can track the chargeable message count with the [Message Usage Dashboard](https://help.sap.com/docs/integration-suite/sap-integration-suite/usage-details).

## Does CPITracker share any information about my SAP Cloud Integration tenant with third parties?

Absolutely not. You can easily verify this fact for yourself by examining the integration flow. There is no inbound communication to CPITracker and the only outbound communication is to your update handler integration flow when updates are detected. The update handler is not part of CPITracker and what you choose to do in that integration flow is, of course, up to you.

## Isn't CPI an outdated abbreviation?

You are quite right. The SAP Cloud Platform Integration name (which is what CPI is an abbreviation of) was changed to SAP Cloud Integration in 2021, when SAP Cloud Platform was renamed to SAP Business Technology Platform.

## Then why are you still using it?

Good question. The project was actually already [renamed once](https://community.sap.com/t5/technology-blogs-by-members/hcitracker-is-now-cpitracker/ba-p/13375329), when HANA Cloud Integration became SAP Cloud Platform Integration. However, there is no alternative abbreviation that 1) is current, 2) has consensus and 3) I like. So for now, I'm keeping the CPITracker name. It also aligns quite nicely with the name of my other [SAP Cloud Integration open source project](https://github.com/mwittrock/cpilint).

## Why does the main CPITracker process have transaction handling enabled?

If an error happens _after_ the current characteristics have been written to the data store, we want that data store write to be rolled back. Otherwise, updates could be lost.

## How do I report a CPITracker issue?

If you encounter a bug in CPITracker, please [create an issue](https://github.com/mwittrock/cpitracker/issues) here on GitHub. If you have made any changes to the integration flow, I do ask you to reproduce the problem in an unmodified version of CPITracker and to not create an issue, if the bug only occurs in your modified integration flow.

## Why am I seeing a "Script may not pass XML message to Sequence Flow" warning in the CPITracker integration flow?

The updates XML document is generated by a Groovy script step and subsequently validated by an XML Validator step. The warning informs us that since a Groovy script step can generate non-XML output, it might not be sending XML to the XML Validator step, which obviously requires XML input.

This is not an error, in other words, and in CPITracker's case, this warning can be safely ignored, since the Groovy script step does in fact generate XML.

## The CPITracker and CPILint logos are sort of similar. Have you got a theme going?

Well spotted! There is in fact a theme. What the theme _is_, however, is for me to know and you to find out.

## Do people actually read these FAQs all the way to the end?

In your case, yes.