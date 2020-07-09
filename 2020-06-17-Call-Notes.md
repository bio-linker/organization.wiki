    Welcome to The Carpentries Etherpad!


This pad is synchronized as you type, so that everyone viewing this page sees the same text. This allows you to collaborate seamlessly on documents.

Use of this service is restricted to members of the Software Carpentry and Data Carpentry community; this is not for general purpose use (for that, try etherpad.wikimedia.org).

Users are expected to follow our code of conduct: https://docs.carpentries.org/topic_folders/policies/code-of-conduct.html

All content is publicly available under the Creative Commons Attribution License: https://creativecommons.org/licenses/by/4.0/

previous notes https://github.com/bio-linker/organization/wiki/2020-06-11-Call-Notes

## Date / Time 
17 June 2020 11:00 EST (Wed) 

video/voice @ https://ufl.zoom.us/j/ (meeting ID: 389-577-723)

notes @ https://pad.carpentries.org/collab 

## Attendees 
Jorrit, Michael, Jose

 ## Agenda  
1. previous action items 
1. Code Potluck (you bring the code, we bring the data)
1. update on calculating and indexing similarity hashes (Michael, Jorrit)
1. Zenodo (Jorrit) 
1. Infrastructure commitments / update (e.g., DwC-A corpus, Preston observatories, performance, deeplinker domain migration, https://linker.bio instead of https://deeplinker.bio ) (Come up with infrastrure shopping list + proposals to do "cloud" service instead of hosting machines at ACIS.)
1. update on R package related to "preston" content tracking: https://github.com/cboettig/contentid and https://github.com/jhpoelen/reston 
1. paper #2: "Toward Reliable Digital Natural History Specimen Object References" - Connect NSid / Digital Specimen Object to our research ques)tions (related by the SPNHC
1. paper #3 "Advocate proper practice when using DOIs" ~ augment DOIs with additional technique to allow for better dataset referencing (related to Digital Data Conference) (e.g., brainstorm about paper that discusses the robustness of applying similarity hashes on combination with sha256 hashes and text extractors like Apache Tika . )
1. Discuss follow-up grant opportunities (related to paper #2, paper #3)

## Action Items
1. (Jose, Michael, Jorrit, ongoing) Author paper #2 - What is needed to redo the "Toward Reliable ..." paper so that it applies to individual digital specimen object? Can we write a paper "Toward Reliable Digital specimen object references" ? Use https://drive.google.com/drive/folders/1WErBo2AJSC8GrY43PnciEcN8hq7Fds2N?usp=sharing to share ideas.
1. (Jorrit, Jose, ongoing) NSF directorates / programs for future grants
1. (Jose, ongoing) - author and share a 2-pager "mindshare" with Bill at NSF
1. (Michael, Jorrit: ongoing) - look into blocking methods appropriate for dwca datasets / records (morphed into TLSH)
1. (Michael, Jorrit, done) - add Digital Data presentation abstracts + slides + recordings to OSF
1. (Michael) - prepare NSF annual report

## Notes

Jose - am still working on the write-up thoughts in preparation for a proposal

Michael - am working on preparing a NSF report 

Jose - I've requested a year no-cost extension for Sept 2021  and it was granted.

Jorrit - Digital Data presentations / videos are available at:

Poelen, J.H., Fortes, J., Elliott, M.J., 2020. Reliable dataset identifiers are essential building blocks for reproducible      research . https://doi.org/10.17605/OSF.IO/AT4XE    

Poelen, J.H., Boettiger, C., 2020. Reliable Data Use In R.  https://doi.org/10.17605/OSF.IO/VKJ9Q

Jorrit - an idea that might help with the writeup or connecting to ongoing projects: relates to GloBI (https://www.globalbioticinteractions.org/?interactionType=eats&sourceTaxon=Enhydra%20lutris), where sometimes online datasets became inaccessible and it would help to have a way to reliablly reference them. GloBI stores data with iNaturalist, which could be crawled and prestoned just like GBIF/etc. GloBI github contains "provenance starting points" that could be used for this purpose. The dream: replace that link (e.g. https://github.com/globalbioticinteractions/inaturalist/archive/59c31764cf861433f23240a777ebc7bc2a51381e.zip) with a provenance log hash and the specific coordinate in that log of the asset used by GloBI.

Jose - many researchers go to GBIF/iDigBio and download a dataset, which gets a DOI/etc identifier. Dr. X uses 10% of downloaded records, producing a new dataset that is not necessarily identifiable. iDigBio can track where a record came from, but that information doesn't travel with the record. How do we propagate it? "IT provenance"

Jorrit - the information in the record can be used as a kind of fuzzy identifier for itself

Jorrit - can we do the same idea as GenBank? Take a record and search through lots of other records for similar ones? Say Dr. X published a dataset with a paper. We can Tika it to extract text information, then "blast" it to find where the data came from

Jose - it boils down to indexing and querying record data. Some technical concerns: dirty data, incomplete data. Also, some scalability concerns with 

Jose - suggests to mention PachyDerm - https://www.pachyderm.com/

Jorrit - also https://galaxyproject.org/ - run out of Penn State

Jose - we should be mindful of these projects going forward

Jorrit - GloBI paper https://www.globalbioticinteractions.org/about#cite  Jorrit H. Poelen, James D. Simons and Chris J. Mungall. (2014). Global Biotic Interactions: An open infrastructure to share and analyze species-interaction datasets. Ecological Informatics. https://doi.org/10.1016/j.ecoinf.2014.08.005.

<Jose leaves>

Jorrit - three ideas have come up:
1. keep track of what was processed in the past (fixes A->B->A issue)
2. batching; some context travels with the statements (now, in the form of a named graph)
3. keep a context in the form of a tree of graphs

Jorrit - step 1: emit lists of one statement instead of one statement

Things to do:
a. Use datasets instead of quads as input/output
b. Index TikaTLSH hashes
