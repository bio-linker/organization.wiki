previous notes  https://github.com/bio-linker/organization/wiki/2020-05-18-Call-Notes

## Date / Time 
21 May 2020 14:00 EST (Thu) 

video/voice @ https://ufl.zoom.us/j/ (meeting ID: 389-577-723)

notes @ https://pad.carpentries.org/collab 

## Attendees 
Jorrit, Michael, Jose

 ## Agenda  
1. previous action items 
1. update on paper #1 "Toward Reliable Biodiversity Dataset References" - pending Deb's comments / input
1. Code Potluck (you bring the code, we bring the data)
1. brainstorm about paper that discusses the robustness of applying similarity hashes on combination with sha256 hashes and text extractors like Apache Tika . 
1. update on calculating and indexing similarity hashes (Michael, Jorrit)
1. Pensoft / Plazi (Jorrit) 
1. Infrastructure commitments / update (e.g., DwC-A corpus, Preston observatories, performance, deeplinker domain migration, https://linker.bio instead of https://deeplinker.bio ) (Come up with infrastrure shopping list + proposals to do "cloud" service instead of hosting machines at ACIS.)
1. Plan conference agenda, abstract submission and attendance

    * virtual Digital Data in Biodiversity Research (June 2020, deadline 24 April 2020) 

    * (pending) virtual SPHC (June 2020) 

1. update on R package related to "preston" content tracking: https://github.com/cboettig/contentid and https://github.com/jhpoelen/reston 
1. paper #2: "Toward Reliable Digital Natural History Specimen Object References" - Connect NSid / Digital Specimen Object to our research questions (related by the SPNHC) 
1. paper #3 "Advocate proper practice when using DOIs" ~ augment DOIs with additional technique to allow for better dataset referencing (related to Digital Data Conference)
1. Define research activities/goals for spring 2020 (e.g., NSid, paper on digital specimen referencing) 
1. Discuss follow-up grant opportunities

## Action Items
1. (Michael, ongoing) - (paper #1) regenerate figures after applying patch (?) / if the overlap iDigBio registered data with GBIF, we can patch the provenance logs. If not, we might have to consider to drop the figure or exclude period July-October 2019.
1. (Jose, Michael, Jorrit, ongoing) Author paper #2 - What is needed to redo the "Toward Reliable ..." paper so that it applies to individual digital specimen object? Can we write a paper "Toward Reliable Digital specimen object references" ? Use https://drive.google.com/drive/folders/1WErBo2AJSC8GrY43PnciEcN8hq7Fds2N?usp=sharing to share ideas.
1. (Jorrit, ongoing) NSF directorates / programs for future grants
1. (Jose, ongoing) - author and share a 2-pager "mindshare" with Bill at NSF
1. (Michael, Jorrit: ongoing) - look into blocking methods appropriate for dwca datasets / records
1. (Michael, done) - schedule hack-a-thon for approx. 2nd week of May
1. (Michael, pending) - write recipe to generate elastic search index from preston observatory (add version numbers)
1. (Jorrit, ongoing) - try to produce results reported in https://github.com/bio-linker/preston-content-indexer 
1. (Michael, ongoing) Make edits (text and figures)
1. (Michael, ongoing) Draft a response letter

## Notes

Jorrit - comments on the new draft:
- "aggregator", it's not perfect -- is there a better term?
- In the abstract, change "upload" to "retrieve"
- in addition to computation time, mention that the resources (memory) needed is constant
- "include consistent taxonomic information" > "to map taxonomy information to the GBIF Backbone"
- DataONE: they aggregate metadata. They make metadata associated with datasets searchable/etc. Maybe not a big deal
- Maybe we should remove the bit about "we only exposed the set of provenance hashes collected... produce any results"; the Zenodo publications are mostly just there to be used with preston, we use hash-archive.org as our  search index
- What about including a section detailing exactly how each aggregator was used to find provider URLs?

Jose - "for example, to add alternate taxonomic information" to be forward-compatible; GBIF is thinking of preserving original taxonomic information when adding their own

Regarding memory usage of SHA-256

Jose - "computation time and space scale linearly and remain constant, respectively, with ..." and in the following setence, "should take twice as long but use the same amount of memory"

