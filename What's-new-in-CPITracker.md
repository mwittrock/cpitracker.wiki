This page lists the changes, new features and fixes introduced with each new version of CPITracker.

# Version 1.0.2 (released March 29th, 2026)

## New features

CPITracker now distinguishes between the Groovy versions of the 1.x and 2.x Script steps. The latter version is stored in the new `groovy.version.v2x` characteristic. Adding a new tracked characteristic requires modifying the `updates.xsd` XML Schema, so please update this file if you use it anywhere.

# Version 1.0.1 (released May 15th, 2024)

## Fixes

Fixed an issue where an update to SAP Cloud Integration's JavaScript engine would cause an XML validation error in CPITracker. Please note that the `updates.xsd` XML Schema was modified, so if you use this file anywhere, please update accordingly.

# Version 1.0.0 (released April 13th, 2024)

The initial release of CPITracker.