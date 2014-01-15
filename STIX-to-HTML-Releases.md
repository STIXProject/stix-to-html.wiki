stix-to-html 1.0 beta 3
===

Main purpose of beta3
====
The main goal of this release is to have broader coverage of the child elements, more consistent display of data, and fix known bugs.

What's changed
====

issue #1: fixed command handling where ##comma## delimited fields were used inside cybox:Properties

issue #2: added customization example of how to add a customize stix-to-html output

issue #4: added an example simplified object template (email object)

issue #5: Top level Threat_Actor list shows each entry as [Threat Actor, no Title] even when there is a Title

issue #6: Top level Campaign list should use Title fields rather than just "Other"

issue #7: Campaign display needs to support the Attribution field for linking to related Threat_Actor entries

issue #8: Threat Actor display needs to support the Associated_Actors and Associated_Campaigns fields for linking to related Threat Actor and Campaign entries

issue #9: Broken expand link on Victim_Targeting/Identity

issue #10: id links not expanding on a document with one main TTP with nested related TTPs

issue #11: add support for missing fields on incidents

issue #12: Ensure all of the children of top level items are supported

issue #13: enable the assorted descriptions on the top level items to be displayed as pre-formatted text

issue #14: couple minor UI issues (spacing and colors)

issue #15: make "document contents icons" link to their corresponding sections in the document