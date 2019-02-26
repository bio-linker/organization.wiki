# Abstract
More efficient ways to detect notifications of new occurrence records for specific trait (e.g., body size), taxonomic name strings, geospatial domain, by data source /collection to update checklists, notify publishers of data use. Existing prototypes available, and joins across different datasets (e.g., idigbio,gbif, inaturalist, partial traitbank) leaves much to be desired in reproducibility (which versions were used) and efficiency (timely notification).   

Jen still is interested in only occurrence - when, where, what of occurrence. One extension to that is the invasive species people who wanted to filter out "not interesting" taxa. Needs to know that the system is stable enough to have users rely on it.

# Points of Contacts
Jen Hammock 
Encyclopedia of Life / Trait Bank / GUODA

# Shopping List
from https://github.com/bio-linker/organization/wiki/2019-02-19-Call-Notes 

Steps towards implementing the use case.

1. understand prior work and use case (<--- work on this first, Michael, Icaro)
2. get data into spark (Icaro, Jorrit)
3. pre-process all the data optimized for change detection (Michael)
4. generating the general change list
5. generate change list based on records of interest previously expressed by users (e.g., the diff)
6. provide links to access to the general and specific change lists (consider re-using https://gimmefreshdata.github.io ). 


# Links

 * https://gimmefreshdata.github.io
 * https://github.com/gimmefreshdata/freshdata/wiki/architecture
 * https://github.com/bio-linker/organization/wiki/Use-Case---FreshData

