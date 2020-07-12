previous notes https://github.com/bio-linker/organization/wiki/2020-07-01-Call-Notes

## Date / Time 
9 July 2020 14:00 EST (Wed) 

video/voice @ https://ufl.zoom.us/j/ (meeting ID: 389-577-723)

notes @ https://pad.carpentries.org/collab 

## Attendees 
Jorrit, Michael, Jose

 ## Agenda  
1. previous action items 
1. discuss what to share openly and what to not share openly 
1. talking points "invite only" workshop by Beth Plale (Jose)
1. update on calculating and indexing similarity hashes (Michael, Jorrit)
1. explore "our" EAGER to Parasite Tracker via GloBI (15 mins)
1. Infrastructure commitments / update (e.g., DwC-A corpus, Preston observatories, performance, deeplinker domain migration, https://linker.bio instead of https://deeplinker.bio ) (Come up with infrastrure shopping list + proposals to do "cloud" service instead of hosting machines at ACIS.)
1. paper #2: "Toward Reliable Digital Natural History Specimen Object References" - Connect NSid / Digital Specimen Object to our research ques)tions (related by the SPNHC
1. paper #3 "Advocate proper practice when using DOIs" ~ augment DOIs with additional technique to allow for better dataset referencing (related to Digital Data Conference) (e.g., brainstorm about paper that discusses the robustness of applying similarity hashes on combination with sha256 hashes and text extractors like Apache Tika . )
1. Discuss follow-up grant opportunities (related to paper #2, paper #3)
1. Code Potluck (you bring the code, we bring the data)
1. update on R package related to "preston" content tracking: https://github.com/cboettig/contentid and https://github.com/jhpoelen/reston 

## Action Items
1. (Jose, Michael, Jorrit, ongoing) Author paper #2 - What is needed to redo the "Toward Reliable ..." paper so that it applies to individual digital specimen object? Can we write a paper "Toward Reliable Digital specimen object references" ? Use https://drive.google.com/drive/folders/1WErBo2AJSC8GrY43PnciEcN8hq7Fds2N?usp=sharing to share ideas.
1. (Jorrit, Jose, ongoing) NSF directorates / programs for future grants / author and share a 2-pager "mindshare" with Bill at NSF
1. (Michael, Jorrit: ongoing) - look into blocking methods appropriate for dwca datasets / records (morphed into TLSH)
1. (Michael, ongoing) - prepare NSF annual report
1. (Michael, Jorrit, done) Include Tika/Lucene information in wiki
1. (Jorrit, Michael) - produce a couple slides for next week's workshop (can be technical) by Sunday

## Notes

Michael - NSF annual report / https://docs.google.com/document/d/1lj9X468h1MtRVA2Zh_wu36BjGANJ0LqC93vdD53-kVw/edit?usp=sharing
- 

Jorrit - suggests to ask questions in the document as inline comments

Michael - added https://github.com/bio-linker/organization/wiki/Indexing-Contents-for-Similarity-Queries . 

Jorrit - note that our TLSH library has some fixes to allow for >2GB files to be hashed "patched" version at https://github.com/bio-guoda/preston/blob/a29beecb3abf36a0825a12c90a84a118593b505c/src/main/java/com/trendmicro/tlsh/Tlsh.java / https://github.com/trendmicro/tlsh/issues/84 

Jose - Plale workshop - touch of three things - (a) Fortes bio/work - (b) iDigBio informatics  (c) reliable references. Considering to re-use Michael's presentation, however, this presentation does not include Preston and/or Similarity hashes.

Jorrit - the OSF publication contains Michael's presentation - Poelen, J. H., Fortes, J., & Elliott, M. J. (2020, June 12). Reliable dataset identifiers are essential building blocks for reproducible research. https://doi.org/10.17605/OSF.IO/AT4XE 

Jorrit - the location plane / content plane analogy (with Preston performing the Fortes/LoCo transform) might be really helpful. The similarity hashing starts at the content plane. This might be a good approach to incorporating Preston/similarity hashing into the presentation.

Jose - digital specimen object is getting traction - possibility - (a) keep separate from reliable references (b) inject our angle - connect the digital specimen object . 

Jorrit - I think it would be good to try out our ideas outside our little laboratory (option b). Implementing digital specimen objects alongisde extended specimen networks might get messy unless we use the LoCo transform.

Jose - CNRI has an open source project for "managing digital objects with resolvable identifiers at scale", Cordra - https://www.cordra.org 

Jose - specimen objects are possibly the main unit of data, but to consumers, datasets are (as produced through aggregators)

<Jorrit begins presentation>

Three phases in GloBI data integration
1. LoCo transform (tracks, versions, stores datasets, no longer needs internet from hereon)
Then Integrate the collected data into something like a knowledge graph of interactions
2. extract names
3. extract interactions

elton is doing both Preston's job and knows how to process content

If we talk about similarity hashing/record linking,it would be useful to find the most suitable archives that contain a certain identifier (connecting to EAGER work). Finding these identifiers in reliably-referenced datasets. Right now, records are identified by name (e.g. "MSB:Para:27359" references "Schistosomatidae")

Jose - DwC-A references names, your job is to resolve those names

Jorrit - and those names are messy in practice

To sum up
1. Discovering similarities between datasets (could be archived to a taxonomy, previous version) by detecting what's inside
2. replace elton's TSV method by preston's provenance approach
3. Big projects are in limbo, this is a active and easily accessible area to apply our methods

<Michael presents on SHA256 + Tika + TLSH + Lucene>