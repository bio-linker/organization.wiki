previous notes https://github.com/bio-linker/organization/wiki/2020-03-25-Call-Notes 

## Date / Time 
1 Apr 2020 14:00 EST (Wed) 

video/voice @ https://ufl.zoom.us/j/389577723 (meeting ID: 389-577-723)

notes @ https://pad.carpentries.org/collab 

## Attendees 
Jorrit, Michael, Jose (absent)

 ## Agenda  
1. previous action items 
1. Infrastructure commitments / update (e.g., DwC-A corpus, Preston observatories, performance, deeplinker domain migration, https://linker.bio instead of https://deeplinker.bio ) (Come up with infrastrure shopping list + proposals to do "cloud" service instead of hosting machines at ACIS.) 
1. Plan conference agenda, abstract submission and attendance
      * SPNCH Edinburgh June 2020 - (deadline passed, abstract submitted)
* (cancelled) TDWG-summit Sept 2020 (deadline March 31 2020, ) 
* virtual Digital Data in Biodiversity Research (June 2020, deadline 24 April 2020) 
1. update on R package related to "preston" content tracking: https://github.com/cboettig/contenturi and https://github.com/jhpoelen/reston 
1. paper #2: "Toward Reliable Digital Natural History Specimen Object References" - Connect NSid / Digital Specimen Object to our research questions
1. update on paper #1 "Toward Reliable Biodiversity Dataset References" 
1. Define research activities/goals for spring 2020 (e.g., NSid, paper on digital specimen referencing)
1. Discuss follow-up grant opportunities


## Action Items
1. (Jorrit/Michael, done) - add support for recording RSS parse activities in provenance log (new feature)
1. (Michael, ongoing) - regenerate figures after applying patch (?) / if the overlap iDigBio registered data with GBIF, we can patch the provenance logs. If not, we might have to consider to drop the figure or exclude period July-October 2019.
1. (Jose, Michael, Jorrit, ongoing) What is needed to redo the "Toward Reliable ..." paper so that it applies to individual digital specimen object? Can we write a paper "Toward Reliable Digital specimen object references" ? Use https://drive.google.com/drive/folders/1WErBo2AJSC8GrY43PnciEcN8hq7Fds2N?usp=sharing to share ideas.
1. (Jorrit, ongoing) NSF directorates / programs for future grants
1. (Michael, done) - implement activity tracking in Preston
1. (Jose, ongoing) - author and share a 2-pager "mindshare" with Bill at NSF
1. (Michael, Jorrit, Jose: ongoing) - to share candidate titles for talks at TDWG and/or Digital Data
1. (Michael, Jorrit: ongoing) - look into blocking methods appropriate for dwca datasets / records
1. (Jose) - invite Deb to April 15th meeting to talk about her comments on paper #1

## Notes

Jose - re: engage with Deb - SPNHC was cancelled, so no need to abstract. 

Jorrit - I'd like to talk to her about Deb's comments on the paper.

Michael - a first pass at activity tracking in preston has been released v0.1.12. Now working on verifying the version. 

Jorrit - Preston v0.1.12 has been deployed on Germany server.

Jose - the 2-pager is pending, waiting for a good time to move forward on this.

Michael - re: blocking method - hashing method that preserves distance ~ locality sensitive hashing. A place to get started. Explaining blocking method - explained in Locality Sentitive Hashing paper (add reference) 

(TLSH: A Locality Sensitive Hash, https://github.com/trendmicro/tlsh/blob/master/TLSH_CTC_final.pdf)

Jorrit - Idea to use provenance to use different versions of some data endpoint URs - 

Jose - suggests to start with one of the method and try out how good they are. Do the similarity of the datasets related to the amount of differences? E.g., is the distance between two datasets bigger if there's 1 record different vs. 10 records difference.

Jorrit - could make a test set by chopping up the ones we have -- take out a random number of records and compare the altered wth the original.

Jose - infrastructure - no updates from the ACIS labs, still looking at hardware versions, requirements. considering NVMe storage / what can be done to provide a jenkins-like (e.g., job processor) capabilities. Didn't tackle the easy question of tackling the easy question of extending the "archival" storage. 

Jose - re: where do we go from here - one of the questions with duplicate (similar) datasets - similarity due to newer versions or unprovenanced branching (copy + alter) --> given a dataset, links or some associated partial view of the universe of datasets that identify which datasets are the closest (related to T-Man concept). Typical question: how can I find related, similar datasets so I can find (relevant) updated or additional information.  Discovery of similar datasets - not practical to do manually. But . . . if you have them linked, or some similarity bin, you can simplify the approach greatly. What are the similar datasets? Subdivided in questions : what is the extent of similarity - every dataset has some overlap with other datasets - how would we gauge the amount of difference from the hash differences. How to retrieve similar dataset by some metric (e.g., 90% similar)? Then there are issues - how do you maintain the graph over time on new datasets coming in, so dataset could leave. What could be an infrastructural embodiment of this. 

Jorrit - should we incorporate the provenance as a way to hint towards the similarity of a dataset?

Jose - what the provenance would allow us to say -- given two datasets with similarity, and one evolved from the other (among other possible relationships). There may be more metadata than similarity and provenance. The two can complement each other (how much do datasets change as they evolve?)

Jorrit - which algorithms are used in bioinformatics to compute similarity between genetic material . 

Jose - BLAST (https://en.wikipedia.org/wiki/BLAST_(biotechnology)) is an algorithms that is commonly used . 

Jose - we might also consider the use of Merkel trees for computing similarity or finding differences. e.g. hash groups of records in a dataset, hash the hashes of those record groups, etc. May be sensitive to permutations, may need to preprocess data

Jorrit - I have a practical concern: data can be lost (e.g. lose access to a remote server), how are we going to be resilient to such losses?

Jorrit - When did you last take a copy? 

Michael - I've synced the February copy of GBIF/iDigBio/BioCASe from Germany server.

Jose - contact IT and ask them to backup some archive location. They might already have a solution that we can re-use. IT ~ University of Florida IT folks + ACIS team to talk to them. This concerns disaster recovery.

Jorrit - can you work from home and access all the data? 

Michael - yes, I have access to preston.acis.ufl.edu (and deeplinker.bio) and to a modest VM in the ACIS servers

Jose - pick out what we need (e.g. a USB external drive) and check with IT (ultimately, check with Purchasing)

Jorrit - IO speed is important, and be wary of USB3 issues if using Linux

Jorrit - I've been working on creating a bridge between Preston and R ("Reston") https://github.com/jhpoelen/reston - https://github.com/cboettig/contentid / for traversing Preston provenance log history, giving a database-like interface to provenance graphs

jorrit - "<71265ee1-66e3-4c73-8ef4-acbfe9529538>" appears to be a valid URI from 1998, but not from 2005. A valid one would be <urn:uuid:71265ee1-66e3-4c73-8ef4-acbfe9529538> . <http://gbif.org/dataset/... > is too.  Idea would be to start a "new" preston archive consisting of re-processed provenance logs, one version at a time. Old version 12,3,4,5... 50 . New version would also have 50 reprocessed versions. 

old prov version 1 -> preston process  -> new prov version 1 

would lose the connection to the original provenance hash of the prov version1, but would retain its contents. 

preston "import and process" -> informed by the imported provenance log and the 

new prov version 1:
<reprocess activity> <uses> <old prov version 1>

new prov version 2:
<reprocess activity> <uses> <old prov version 2>
<reprocess activity> <uses> <new prov version 1>

preston process hash://sha256/12.... hash://sha256/34.... 

-->
<reprocess activity> <uses> <hash://sha256/12...>
<reprocess activity> <uses> <hash://sha256/34...>
concat all the logs ..... (incomplete thought)

Jorrit - recorded the decision to conform to "modern" URI spec in https://github.com/bio-guoda/preston/issues/55 .

Jorrit - avoid having to create a brand new provenance graph while make sure that provenance logs comply is to select a specific provenance log version to start traversing from:

preston history hash://sha256/123...

instead of 
preston history [blank]

which is actually 

preston history [some root uuid]

preston ls hash://sha256/123...

traverses the history and prints all the provenance logs. 

Alternative is to create a new version index (e.g., a new hexastore), then shadow the content using cascaded remotes:

preston history --remote https://deeplinker.bio/compliant/,https://deeplinker.bio/rebel

preston ls --remote https://deeplinker.bio/compliant/,https://deeplinker.bio/rebel

Note that version indexes can be generated on the fly. 

e.g., 

preston index hash://sha256/1234.... [....]   (create new hexastore version index for provenance log version and depedencies? )

preston history --remote https://deeplinker.bio/compliant/,https://deeplinker.bio/rebel

is like saying: first look at compliant, then look at rebel. 
If compliant only contains a single file, a hexastore index file, pointing the the first complliant log, then you can also imagine a command-line feature:

preston history --start-from hash://sha256/1234.... 

preston ls --start-from hash://sha256/1234.... 

preston history --start-from urn:uuid:71265ee1-66e3-4c73-8ef4-acbfe9529538

where urn:uuid:71265ee1-66e3-4c73-8ef4-acbfe9529538 is the "biodiversity dataset graph"

Michael - RDF N-Quads regexes -- https://www.w3.org/TR/n-quads/#sec-grammar

