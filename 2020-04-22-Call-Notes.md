previous notes https://github.com/bio-linker/organization/wiki/2020-04-15-Call-Notes 

## Date / Time 
22 Apr 2020 14:00 EST (Wed) 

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

## Notes

Michael - right before the meeting I shared some progress on computing TLSH hashes for all content tracked by preston, building an index, and performing fuzzy searches on TLSHs -- see https://github.com/bio-linker/preston-content-indexer

Jose - not a good time to mindshare with NSF given the pandemic and NSF's work on the covid stuff. Bill wanted to have something to shop it around. 
 
 Michael - used elastic search to index semantic hashes (tlsh). Suggesting to use the elastic "fuzzy" search on the semantic hashes to find likely similar candidates for a specific content hash. E.g., you have a content id for eBird of 2018, and you'd like to find newer version of bird. Then, you'd lookup the eBird content id / hash of the 2018, put it into the elastic search, then take the close matches based on their semantic hashes, then more accuratly/ precisely calculate the distance of candate datasets using the TLSH distance metics. 
 
 Michael - you use TLSH hashes unknown to the elastic search index and still find related datasets. 
 
 Jorrit - this makes for a more flexible way to get around a giant network of datasets that is tracked by Preston. 
 
 Michael - more work is needed to apply clustering algithm using the TLSH 128 dimensional vector of quaternary values (four values possible per bucket) as a distance metric.  
 
 Jorrit - now you can create a 1. search UI with "duckduckgo"-like interface: provide urls, gbif datset uuid, gbif doi, content hash and show me similar datasets. 2. create giant network hairballs showing the clustering of datasets registered through the various dataset networks
 
 Jose - suggest to think of scenarios (cases were we can demonstrate the usefulness as well as the efficacy of this method) . 1. leverage preston to quantify similarity of versions of datasets 2. discover - if datasets are not successive version of each other, can we still find similary: a dataset is annotated or otherwise changed, can we still find some degree of similarity between the original and the annotated dataset. First (1.) is useful when managing the aggregation of data. 
 
 Jorrit - see https://github.com/bio-linker/organization/wiki/dwca-diff for different methods for iDigBio GBIF change 
 
 Jose - suggest to use similarity hashes instead of semantic hashes. 
 
 Jorrit - suggesting to immediate start implemented automated workflows to continously index preston tracked datasets and make those indexes availble to the proof-of-concept tools or data products that we are providing.
 
 Michael - calculating similarity hashes across 1.2TB (expecting 600-700GB) worth of DwC-A took about 6 hours on desktop (specs: "nice") . 
 
 Jorrit - how long would it take to do the full indexing. 
 
 Jorrit - we could consider indexing the EML/XML files -- they have useful metadata for searching, e.g. search for "University of Florida"
 
 Jorrit - adhoc COVID-19 collaboration started by iDigBio/GBIF/others about how to pull together all the things we know about the virus's history -- how can we connect publications to specimen? connect taxa of interest to publications? connect taxonomic treatments?
 
Jorrit - https://globalbioticinteractions.org/pensoft - pensoft integration

Jorrit - if we go to record level (rather than dataset level) we can help initiatives like the Pensoft one above

Jose - we need to understand what the big picture is: from data gathering, publication to integration? We are concerned about linking to data to publications. Bi-directional linkage between provider <> authors (e.g., datasets <> publications) . What do the authors and providers need to do to enable linkage. 

Jorrit - update infrastructure: Michael now has access to all the GBIF/iDigBio data.  DNS update for linker.bio hasn't happened yet. https://linker.bio/search . e.g., https://deeplinker.bio / ~ 10 mins to update a DNS entry.

Jorrit - currently have two ideas for an abstract
 1) On Keeping Track of Changes ... .related to paper #2, focusing on using pragmatic versioning techniques to keep track of the massive amount of data avialable through data networks for reliable/scalabe analysis
 2) [title], with Carl, using data with R; how to use content hashes with R to make scripts more future-proof, and enable the scaling of the things you're calculating; R is becoming more popular, and in order to scale up the data you use, need another approach for versioning besides github (github has small filesize limits)

Jose - what would be the focus of #1?

Jorrit - both (content hash tracking and version similarity tracking). Once you're done with research, would like to know which version of data was used. Allow users to find new versions of data in future analysis. Allows conclusions about changes in results is due to semantic changes in data

Jose - there's three things related to what we do: 1) identifying datasets - making sure identifiers are reliable, 2) deal with versioning - if we have datasets coming from the same provider, 3) given two datasets, what are the differences between them. Abstract title should clearly convey which of these we're talking about

Jorrit - gist of #1: we have a wealth of data coming in, thanks to data networks, that can be cited; the citation problem is sort-of solved (imperfectly). Following Deb's feedback, show benefits of our work: reproducible research, finding similar/updated datasets, showing data network flow, reliable dataset identfication through content hashes

Jorrit - #2: what does implementation of our ideas look like in the context of R?

Jorrit - will share abstract drafts soon for feedback (deadline is Friday! No time specified)

Jorrit - could make docker image with both data and elastic search and maybe web interface; think about minimizing deployment pain. For now, minimal instructions for getting things up and running, we can worry about automation later

Jorrit - could do a hackathon? Maybe invite volunteers. Goal is to work on a demo for the conference

Michael - will make it happen

Michael - can you share preliminary title for abstracts? 

Jorrit: 

Abstract #1 - On keeping track of changes in our data networks to enable reliable, scalable analysis. 

Abstract #2 - "big_data <- sum(small_data): using versioned data in R" (specific to R audience) 




