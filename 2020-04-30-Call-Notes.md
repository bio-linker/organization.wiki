previous notes https://github.com/bio-linker/organization/wiki/2020-04-15-Call-Notes 

## Date / Time 
30 Apr 2020 14:00 EST (Wed) 

video/voice @ https://ufl.zoom.us/j/389577723 (meeting ID: 389-577-723)

notes @ https://pad.carpentries.org/collab 

## Attendees 
Jorrit, Michael, Jose

 ## Agenda  
1. previous action items 
1. update on calculating and indexing semantic hashes (Michael)
1. Pensoft / Plazi (Jorrit) 
1. Infrastructure commitments / update (e.g., DwC-A corpus, Preston observatories, performance, deeplinker domain migration, https://linker.bio instead of https://deeplinker.bio ) (Come up with infrastrure shopping list + proposals to do "cloud" service instead of hosting machines at ACIS.)
1. Plan conference agenda, abstract submission and attendance
* virtual Digital Data in Biodiversity Research (June 2020, deadline 24 April 2020) 
* (pending) virtual SPHC (June 2020) 
1. update on R package related to "preston" content tracking: https://github.com/cboettig/contentid and https://github.com/jhpoelen/reston 
1. paper #2: "Toward Reliable Digital Natural History Specimen Object References" - Connect NSid / Digital Specimen Object to our research questions (related by the SPNHC) 
1. paper #3 "Advocate proper practice when using DOIs" ~ augment DOIs with additional technique to allow for better dataset referencing (related to Digital Data Conference)
1. update on paper #1 "Toward Reliable Biodiversity Dataset References" - pending Deb's comments / input
1. Define research activities/goals for spring 2020 (e.g., NSid, paper on digital specimen referencing) 
1. Discuss follow-up grant opportunities

## Action Items
1. (Michael, ongoing) - (paper #1) regenerate figures after applying patch (?) / if the overlap iDigBio registered data with GBIF, we can patch the provenance logs. If not, we might have to consider to drop the figure or exclude period July-October 2019.
1. (Jose, Michael, Jorrit, ongoing) Author paper #2 - What is needed to redo the "Toward Reliable ..." paper so that it applies to individual digital specimen object? Can we write a paper "Toward Reliable Digital specimen object references" ? Use https://drive.google.com/drive/folders/1WErBo2AJSC8GrY43PnciEcN8hq7Fds2N?usp=sharing to share ideas.
1. (Jorrit, ongoing) NSF directorates / programs for future grants
1. (Jose, on hold) - author and share a 2-pager "mindshare" with Bill at NSF
1. (Michael, Jorrit, Jose: ongoing) - to share candidate titles for talks for Digital Data - deadline April 24th
1. (Michael, Jorrit: ongoing) - look into blocking methods appropriate for dwca datasets / records
1. (Michael, done) add page to describe experiments with LSH (https://github.com/bio-linker/organization/wiki/Locality-Sensitive-Hashing)
1. (Jose, done) - invite Deb to April 15th meeting to talk about her comments on paper #1
1. (Michael) - schedule hack-a-thon for approx. 2nd week of May
1. (Michael) - write recipe to generate elastic search index from preston observatory (add version numbers)
1. (Jorrit) - try to produce results reported in https://github.com/bio-linker/preston-content-indexer 
1. Make edits (text and figures)
1. Draft a response letter

## Notes

Michael - goes over the review comments following the received Ecological Informatics reviews for paper #1 . See https://docs.google.com/document/d/1rpivLjxuEXMRJPPc3_AF_9WLXCG_12ziLFLB91ldUYI/edit?disco=AAAAJVTnUNA .

Michael - suggests to add "Future Work" section to document follow up

Jose - Agree 

Michael - script for separating iDigBio/GBIF/BioCASe observatories: https://github.com/bio-linker/linkrot-contentdrift-figures/blob/master/separate-gbif-idigbio-biocase.py