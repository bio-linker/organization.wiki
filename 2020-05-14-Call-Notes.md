previous notes https://github.com/bio-linker/organization/wiki/2020-05-06-Call-Notes

## Date / Time 
14 May 2020 14:00 EST (Thu) 

video/voice @ https://ufl.zoom.us/j/389577723 (meeting ID: 389-577-723)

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

Jose - SPNHC will probably be a small audience, so it's not vital. Still welcome to present if desired.

Jorrit - maybe we think on whether to present at SPNHC

Jorrit - "Data Network Reliability" section title could be changed; we could word it to be easier to read; "URL Reliability in Data Networks"

Jorrit - some language can be trimmed; drop "actually", "does not in any way evaluate" > "is not a measure of"

Jorrit - could mention that, because it's a streaming hash, the size of the thing being calculated will not explode processing time. Computing SHA for a set of small files is no worse than computing for one large file of the same size

Jose - maybe just mention that it scales linearly

Jorrit - scales linearly both in time and resources

via "man sha256sum" --> Full     documentation      at:      <http://www.gnu.org/software/core‐utils/sha256sum>
       or available locally via: info '(coreutils) sha2 utilities'
       
       Also see https://worldwide.espacenet.com/patent/search/family/025175897/publication/US2002122554A1?q=pn%3DUS6829355  "Device for and method of one-way cryptographic hashing" via https://en.wikipedia.org/wiki/SHA-2 .

Shopping list:
1. Maybe a few more comments form Dr. Fortes will come
2. Update publications (Michael will send Jorrit hash of last provenance logs for GIB/BHL/DataONE)
3. Publish figure generation scripts on Zenodo
4. Cite new publications
5. Update response letter and send around (maybe google doc)
6. Convert to Word format
7. Submit

 Michael - figure generation scripts at https://github.com/bio-linker/linkrot-contentdrift-figures

Jorrit - I've added a new feature to Preston to support two kinds of hashes: TLSH and TLSH+Tika. I settled on combining Tika and TLSH instead of saving an intermediate Tika version of each content, then calculating TLSH on that. Can be done in parallel

Jorrit - calculting about 1 Tika-TLSH per second. Noticed that several Tika-TLSH hashes share the same SHA256; looking into those files, they shared a really big vernacular file, but the small, important files were different, but not big enough to change the TLSH. The connection between these files may not be similarity, but rather shared publisher

Jorrit - "fake words" approach allows you to consider very common/repeated words when evaluating buckets

Bucket 1: F1
Bucket 2: F1
...
For the index, you would index the phrase "F1 F2 F2"

https://github.com/castorini/anserini/blob/master/docs/approximate-nearestneighbor.md

Tommaso Teofili and Jimmy Lin. Lucene for Approximate Nearest-Neighbors Search on Arbitrary Dense Vectors arXiv:1910.10208, October 2019.

hash://tika/

hash://tikash/

hash://tikatlsh/

hash://tika-tlsh/

hash://tlsh/

hash://tika-tlsh/




