The Biomass Harvest extension is derived from the Base Harvest extension but also supports the partial thinning of cohorts. The Biomass Harvest Extension is only compatible with succession extensions that use the same cohort type, in this case cohorts with species, age, and aboveground biomass data.

## Custodian

Eric Gustafson

## Roadmap

Future versions

## Release History

Version 3.0 (alpha 1) -- August 2015
* Resolution for GitHub Issue-2 (Time span of subscribed harvests)
* Enable pre-salvage harvest (new stand requirement tied to Base BDA) and using percentage of stands as harvest target
* Fix bug which was impacting the ability of stands to meet the MinTimeSinceLastHarvest requirement. The initial time since harvest wasn’t being initialized correctly
* Resolution for GitHub Issue-4 (Duplicate entries in harvest Summarylog.csv)
* Resolution for GoogleCode Issue-4 (extra info in prescription file)
* Updated the project to use the new multi-file staging scripts in SDK v6 release 6.
* Resolution for GoogleCode Issue-26 (patch-cutting)
* Use NuGet package manager for libraries
* Updates to User Guide from extension owner (Eric G.) April 2015
* Fix bug with event log reporting where two columns were incorrectly merged together