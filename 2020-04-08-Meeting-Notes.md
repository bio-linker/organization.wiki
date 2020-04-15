previous notes https://github.com/bio-linker/organization/wiki/2020-04-01-Call-Notes 

## Date / Time 
8 Apr 2020 14:00 EST (Wed) 

video/voice @ https://ufl.zoom.us/j/389577723 (meeting ID: 389-577-723)

notes @ https://pad.carpentries.org/collab 

## Attendees 
Jorrit, Michael, Jose

 ## Agenda  
1. previous action items 
1. Infrastructure commitments / update (e.g., DwC-A corpus, Preston observatories, performance, deeplinker domain migration, https://linker.bio instead of https://deeplinker.bio ) (Come up with infrastrure shopping list + proposals to do "cloud" service instead of hosting machines at ACIS.) 
1. Plan conference agenda, abstract submission and attendance
* virtual Digital Data in Biodiversity Research (June 2020, deadline 24 April 2020) 
1. update on R package related to "preston" content tracking: https://github.com/cboettig/contentid and https://github.com/jhpoelen/reston 
1. paper #2: "Toward Reliable Digital Natural History Specimen Object References" - Connect NSid / Digital Specimen Object to our research questions (related by the SPNHC) 
1. paper #3 "Advocate proper practice when using DOIs" ~ augment DOIs with additional technique to allow for better dataset referencing (related to Digital Data Conference)
1. update on paper #1 "Toward Reliable Biodiversity Dataset References" - pending Deb's comments / input
1. Define research activities/goals for spring 2020 (e.g., NSid, paper on digital specimen referencing) 
1. Discuss follow-up grant opportunities


## Action Items
1. (Michael, ongoing) - regenerate figures after applying patch (?) / if the overlap iDigBio registered data with GBIF, we can patch the provenance logs. If not, we might have to consider to drop the figure or exclude period July-October 2019.
1. (Jose, Michael, Jorrit, ongoing) Author paper #2 - What is needed to redo the "Toward Reliable ..." paper so that it applies to individual digital specimen object? Can we write a paper "Toward Reliable Digital specimen object references" ? Use https://drive.google.com/drive/folders/1WErBo2AJSC8GrY43PnciEcN8hq7Fds2N?usp=sharing to share ideas.
1. (Jorrit, ongoing) NSF directorates / programs for future grants
1. (Jose, ongoing) - author and share a 2-pager "mindshare" with Bill at NSF
1. (Michael, Jorrit, Jose: ongoing) - to share candidate titles for talks for Digital Data - deadline April 24th
1. (Michael, Jorrit: ongoing) - look into blocking methods appropriate for dwca datasets / records
1. (Michael) add page to describe experiments with LSH 
1. (Jose) - invite Deb to April 15th meeting to talk about her comments on paper #1

## Notes

Michael - related to regenerating figures: using "proper" parsing instead of regexes . Migrated the Jupyter notebook to a standalone script. Hard to automate Jupyter notepad. Working through one bug at a time.

Michael - about paper #2 - because SPNHC is delayed - does that change our deadlines? 

Jose - we still would like to write it, but not constrained by SPNHC deadlines.

Michael - about the blocking method - just playing around with LSH (locally sensitive hashing methods) - low distances even without sorting - using darwin core archives + difference versions - concatenated all the text in a dwca into a single text file. Distances for different versions for a single files - small distances for comparible versions. 

Jose - did you find some general property?

Michael - observed expected result:  distances between versions decrease when they are more similar. It is up to the user to pick a theshold of the distance metric to make trade-off between false positives / false negatives. 

Jorrit - can you please create a page that describe results?

Michael - file size might a proxy for the distance. 

Jorrit - "preston verify" includes the file size of the verify / you can disable hash verification and just check for whether the file is present .

Jorrit - Apache Spark has some LSH algorithms implemented, suggest to check. 

Jorrit - Could we use tools like "parallel" in combination with "preston" and "zip" to do these computations at scale? 

Jose - Michael placed an order for SSDs for home delivery / no decision yet on the new guoda (sobami, like chobani)

Michael - Seagate external 2TB SSD. USB 3.0 / virtual machine on campus are disk bound (NFS probably).

 <Reston presentation begins>

Jorrit - wanted to see how easy it is to stream preston provenance from an online resource, e.g. internet archive; see https://github.com/jhpoelen/reston

Jorrit - Carl Boettiger's contentid: register(url) returns associated hash, resolve(hash) returns associated url



