previous notes https://github.com/bio-linker/organization/wiki/2020-06-04-Call-Notes

## Date / Time 
11 June 2020 11:00 EST (Thu)

video/voice @ https://ufl.zoom.us/j/ (meeting ID: 389-577-723)

notes @ https://pad.carpentries.org/collab

## Attendees
Jorrit, Michael, Jose

## Agenda
1. previous action items 
1. update on paper #1 "Toward Reliable Biodiversity Dataset References" - pending Deb's comments / input
1. Plan conference agenda, abstract submission and attendance
* virtual Digital Data in Biodiversity Research (June 2020, deadline 24 April 2020)  
1. Code Potluck (you bring the code, we bring the data)
1. brainstorm about paper that discusses the robustness of applying similarity hashes on combination with sha256 hashes and text extractors like Apache Tika . 
1. update on calculating and indexing similarity hashes (Michael, Jorrit)
1. Pensoft / Plazi (Jorrit) 
1. Infrastructure commitments / update (e.g., DwC-A corpus, Preston observatories, performance, deeplinker domain migration, https://linker.bio instead of https://deeplinker.bio ) (Come up with infrastrure shopping list + proposals to do "cloud" service instead of hosting machines at ACIS.)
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

Jose - talking about co-existence of content-based and DOI-based approaches. 

Jorrit shows an example of coexistance of DOIs and content IDs using https://github.com/bio-guoda/preston/issues/63 

Jorrit - someone opened an issue on GitHub about using Preston to collect download datasets (and media) associated with GBIF download DOIs, producing provenance along the way. I implemented a new feature in Preston to do exactly that. GBIF doesn't provide a direct link between DOI and download link, so I had to do some sketchy stuff to automatically find that connection.

Jose - a few thoughts regarding coexistance of DOIs and content IDs: image a figure that has two parallel planes, #1 a DOI plane and #2 a content ID plane. How can I go from the DOI plane to the content ID plane? And back? If we can do this, what is doable in one plane more easily than in the other? Think fourier transforms, e.g. time vs frequency domain.

Jose - if we have coexistance, then we need to consider building the map vs. navigating the map. We should make separate arguments for each, "here's how you build..." "here's how you navigate...".

Jose - reproducibility is important, but not the only consideration. e.g. enable repeatability (doing the same thing with different data).

Jose - navigating the content-based plane (or plane)

Jorrit - "create reproducible machine learning datasets based on GBIF queries" - https://github.com/bio-guoda/preston/issues/62 . 

Jose - we need to go beyond repeatability when talking about things enabled in the content-based plane ( content-based space ) . And explain how do the DOI plane and content-based plane co-exist and fit together into the existing ecosystem. 

Jorrit - big tree where leaf nodes are published items, connecting nodes are publishers, root is 10. (DOI org)

Jose - I think we should look at the similarity thing in parallel

Jose - we can show that we can do efficient content-based navigation, which is impossible in DOI space. Discovery of similar datasets is one possible use case for the content ID space.

Jorrit - as Jose said, DOIs aren't going anywhere; however, the "machine world" can still deal in content IDs under the hood

Jorrit - we can make different variations on our tika+tlsh process for different use cases; 1) we can extract taxonomic names from text, trash the rest, then apply e.g. similarity hash; 2) can find DOIs, latlongs, timestamps, etc. in the text, link them to the content plane, document similarities

Jose - marketing pitch: these 256 bit hashes uniquely identify, and this leads to other applications, e.g. indexing hashes based on key values inside content

Jose - two possibilities: focus on identifiers, e.g. DOIs and content IDs, or focus on software components (beyond Preston) that operate on the content plane

Jorrit - combine paper #2 with proposal? Use paper #1's future work as template for proposal?

<Jorrit leaves>

Different but uses similar words
https://en.wikipedia.org/wiki/Named_data_networking

Also blockchain, which has entanglement