# The history of CPITracker

CPITracker started life in 2017. For a while I'd been trying out different ways of exploring the underlying components of SAP Cloud Integration (called HANA Cloud Integration at the time), such as the Apache Camel integration framework, the XSLT processor etc. I documented some of these explorations in blog posts on the SAP Community site.

It occurred to me that it would be interesting to track how these components change over time. I'd also been looking for a fun use case for the Twitter receiver adapter. Combining these two ideas, I set out to build an integration flow that could detect updates to the underlying components of SAP Cloud Integration and post about those updates on Twitter. The result of this work was CPITracker (called HCITracker at launch), which I [announced on the SAP Community site](https://community.sap.com/t5/technology-blogs-by-members/introducing-cpitracker/ba-p/13317505) on March 7th, 2017.

Unlike the version which is now available here on GitHub, the original CPITracker integration flow only ran in my own tenant. And it did so for six years, tirelessly posting updates to the Twitter feed (well, except for [one outage](https://community.sap.com/t5/technology-blogs-by-members/cpitracker-is-back-up-and-running/ba-p/13466291)). Slightly under 300 updates were tweeted in total during this period.

Fast forward to April of 2023, when Twitter made a change to their API access tiers that invalidated CPITracker's access keys and tokens. This problem was fixable, but since I was growing somewhat disenchanted with Twitter anyway, I never got round to re-establishing the API access.

Instead, I decided to create an installable version of CPITracker with the Twitter bits removed and replaced with a pluggable update handler. The result is what you see on GitHub today.