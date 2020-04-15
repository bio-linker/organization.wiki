previous notes https://github.com/bio-linker/organization/wiki/2020-04-08-Call-Notes 

## Date / Time 
15 Apr 2020 14:00 EST (Wed) 

video/voice @ https://ufl.zoom.us/j/389577723 (meeting ID: 389-577-723)

notes @ https://pad.carpentries.org/collab 

## Attendees 
Jorrit, Michael, Jose, Deb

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

Jose - suggest to discuss Deb's comments on the "Toward Reliable Dataset References"  and ideas for the virtual SPNHC meeting. 

Deb - re: "reliable dataset reference" paper - 

    1. how do you tell whether you are looking at the same datasets, reliable datasets -> great . I was a little confused by the implementation. Big difference between datasets of iDigbio and DataONE data - idigbio datasets are expected to change, but DataONE datasets are not expected to change much. Stability factor didn't see fair, or interpreted as a negative. Suggest to provide context . 

    2. anecdotal evidence suggests that no one uses raw IPT data

    3. derivate vs raw data - inside the paper - if 


Jorrit - agree that context is important and that evolving data is a good thing, and detect/understand defensiveness resulting from connotations of using unreliable/unstable/unresponsive terms. Need a way to defuse that. Our methods are really an enhancement of existing methods. Reliable referencing of raw data can be used to explain origin of the derived data, and helps to achieve the F, A, and R of FAIR

Deb - what are you trying to say in the paper: dataset should be the data

Should add clarification to paper that graphs are not value judgments, they are a way to characterize the data networks

Jorrit - regarding hashes traveling with data; doing exactly that has proven useful in my own applications using the hash references by tagging records with the hash of the dataset they come from. Additionally, we keep track of which IPT produced which hash at what time. Information in provenance logs can be used to find exactly which dataset (identified by hash) was referenced.

Deb - we do have e-tags, which are hashes of files to see whether something changed. If referencing a set of datasets, you might need to keep track of the hashes of all of those datasets to connect them to the resulting combined dataset

Jorrit - yes! And related hashes can be used and provenance traversed to allow accurate automated citations. A list of citations (a dataset of citations) itself can be hashed, published, and referenced. So e.g. 4000 datasets can be reliably cited using one citations list (one reference in a paper). GBIF and iDigBio are already doing this, but not in a machine-readable manner; it's all HTML pages for human users, so it's nontrivial to automatically expand those citation lists to the original, cited datasets

Deb - if I go to iDigBio and do a search for different recordsets, we can hash that, but the chances of being able to reproduce that hash in the future are slim since recordsets are likely to change

Jorrit - even if referenced data is no longer available at its original location, the hash can be used to verify whether that's the case, and if not, to find another location that has the data

Deb - going to an IPT to get the raw data, then hash it, is different from doing a search of iDigBio and hashing the resulting combined dataset 

Deb - if you can help the community find out whether two records/rows/etc are talking about the same thing (with some level of confidence), diffs would be super useful. An example: herbaria across the world that have big calif. holdings were asked to give their herbarium recods to the calif. consortium of herbaria; they wanted all records georeferenced, and that process took 7 years. Another example: when several different aggregators are giving feedback on records, it's hard to consolidate all of the information; need to do "mental diffs"

Deb - Papers aren't allows to list e.g. 1000 images in the references; are limited to using a few. MorphBank equivalent was to allow users to group images and expose them as a single URL. Those URLs are unique identifiers, even if they no longer resolve

Jorrit - in summary, 1) using these graphs as characterizations rather than judgments is important, 2) the idea of versionoing datasets makes sense (e.g. go back in time and get version that was published, and be able to reliably reference), 3) messaging could be made friendlier

Deb - useful to make an analogy with git (when talking to people familiar with git)

Deb - explanation of provenance should precede the part where we mention its application

<Deb leaves>

Jose - what is the current use for s3?

Jorrit - used to help make it easier to distribute content in a cluster

Jose - we're planning on using Ceph, which exposes s3 interface, and are thinking of using a slice of that storage. Not in the same storage system for HDFS

Jorrit - I've had good experiences with MinIO, so maybe it's worth considering?

(lots of discussion between Michael / Jorrit about similarity hashes and evolution methods)

Jorrit / Michael - suggest to apply similarity hashes LTSH to content, index the similarity hashes with Lucene, then implement workflow: 

Use case "find similar datasets"

1. user gives a content hashe (or even a URL)
2. dataset search looks up the similarity hash for the content hash
3. dataset search does fuzzy search on similarity hash
4. dataset presents the content hashes reilated to the closely matching similarity hashes and their associated urls. 

UI:

enter dataset url or hash: [........]

results:

similar datasets in order of decreasing similarity are:

content hash / url(s) / distance metric

hash://sha256/abcd - https://example.org/data.zip - 0.1 miles
hash://sha256/e123e - https://example.org/data2.zip - 0.2 miles

(another use case) This can be also used to build a graph using T-MAN. 

shopping list:

0. make a list of content hashes and their (current) locations (file:// or http:// or s3://)
1. stream content into LTSH algorithm and calculate similarity hashes for each content hash (soooo-bami ) as in the sooo [the dish] https://www.greedygourmet.com/recipes-for-diets/omnivore/bami-goreng/  
2. record the relationship between the content hash and the similarity hash (e.g., <ash256> <usedToGenerate> <hash://tlsh/12345>  ), where 12345 is excluding the weird prefix (T1....)
3. index these triples by their similarity index
4. publish index somewhere (in preston archive?) 
 
 
 Generating the similarity hashes:
 
 Preston Similar Hash Observatory
 $ preston ls | preston ltsh 
 
 <ash256> <usedToGenerate> <hash://tlsh/12345>
 ....

To index:

$ preston ls -tsv | cut -f1,3  > lucene
1. using the similarity hash as the index and the content hash as the value
2. using the content hash as index for the similarity lookup

$ lucene exact-match hash://sha256/sjsjsj | lucene fuzzy-similarity match > listOfRelatedContentHashesAndTheirSimilarityHashes.tsv + some fuzzy match index

$ calculate distances 



