previous notes https://github.com/bio-linker/organization/wiki/2020-06-24-Call-Notes

## Date / Time 
1 July 2020 14:00 EST (Wed) 

video/voice @ https://ufl.zoom.us/j/ (meeting ID: 389-577-723)

notes @ https://pad.carpentries.org/collab 

## Attendees 
Jorrit, Michael, Jose

 ## Agenda  
1. previous action items 
1. update on calculating and indexing similarity hashes (Michael, Jorrit)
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
1. (Michael, Jorrit, ongoing) Include Tika/Lucene information in wiki

## Notes

Jose - still thinking about sharing ideas with NSF et al.

Jorrit - publication process is still ongoing

Github issues:
65. rdf statements for describing the generation of a tika-hash (https://github.com/bio-guoda/preston/issues/65)
67. express similarity between hashes (https://github.com/bio-guoda/preston/issues/67)
66. implement a range search for similarity hashes (https://github.com/bio-guoda/preston/issues/66)


Jorrit - two problems: 1) create a method to find similar datasets. We've used Lucene to implement a fuzzy search over a set of similarity hashes. We can take a whole provenance log and, in one pass, flag all datasets that are within some TLSH similarity threshold.

Jorrit - I've worked on ways to document, in RDF, the fact that two datasets are similar and to what degre (issues 65 & 67).

Jorrit - regarding #67; the definition of the term "is similar to" the "features" are the elements of the fingerprint (the bins in the TLSH similarity hash) of the content

Jose - is there any metric that would allow you to take 2 pairs of hashes and say "pair 1 has more similar hashes than pair 2"

Jorrit - yes; the TLSH paper defines a distance metric for comparing two TLSHs

Jorrit - shows notes in #67. PROV-like language can be used to say two contents are similar to each other. Some process generates a similarity entity that documents the similarity between two contents.

Jose - we have the SHA256 content hash, then we map it to a TLSH hash. If someone asks "why not use TLSH hash in the first place", what would we say?

Jorrit - TLSH identifies statistics of a content; two very different documents can coincidentally have the same TLSH (low probability); two very similar documents can have the same TLSH with relatively high probability. SHA256 always gives a very different hash regardless of similarity.

Michael - how many "bits of collision resistance" of TLSH?

Jose - what does the indexed TLSH look like?

Michael - an example from the Preston github:
Input TLSH: "deadbeef"
Indexed TLSH: "3 5 11 14 18 22 27 29 34 39 43 46 51 54 59 63"

"deadbeef" is represented in the index as "3 5 11 14 18 22 27 29 34 39 43 46 51 54 59 63" where each integer is a bin-value pair.

Jorrit - 

1. index (for a given sha256, calculate tlsh, index tlsh's)
2. query(for a given tlsh, return similar tlsh, then, via a graph database, retrieve all associated sha256)

Jorrit - I imagine having a "content plane" and overlaying it with a "similarity plane"; the content plane consists of relationships using SHA256 hashes (among other things), and the similarity plane consists of precomputed similarities between the contents identified by those SHA256 hashes.

Jose - maybe we could build a similarity graph that can answer queries for similarities within any threshold using transitive relationships

related to question 1 of https://github.com/bio-guoda/preston/issues/66#issuecomment-652531772 -
Michael - about the workflow implementation - for convenience we'll put it in preston for now, but is conceptually a separate tool. workflow steps:

1. preston takes a full provenance log reference
2. index each each tlsh hashes in this provenance logs
3. (option a) add similarity relations as hashes are indexed
3. (option b) only after indexing all hashes, add all similarity relations on iterating over hashes again

Option A is possible because the similarity relation is symmetric. Option A is easier to implement. We can revert to option B is there's performance issues. 

related to question 2. of https://github.com/bio-guoda/preston/issues/66#issuecomment-652531772 - 

We can program the TLSH distance metric into lucene index. This way we side-step the issue of having to refer to a specific lucene index version. 

Jorrit - decision it so outscope referencing the specific lucene binaries used to calculate the similarity  relations. 

Michael - agrees that the threshold of the similarity "distance" should be recorded somewhere in the similarity calculation activity descriptions.

Michael - the similarity layer does not have to be confined to some threshold. 

Jose - Threshold should be transparent in the recording of the similarity relation. 

Jorrit - I'll create a "optionA" etc. command that takes two TLSH and spits out list of similar ones with associated simlarity hashes (in RDF).



