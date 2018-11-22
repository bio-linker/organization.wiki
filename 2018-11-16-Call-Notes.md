## Date / Time 
16 November 2018 13:00 EST  
@ https://appear.in/jhpoelen

## Attendees 
Jorrit, Matt, Jose

 ## Agenda  
1. use case review / short list 
1. May paper topic / schedule 2018-2020  
1. dataone data pub http://doi.org/10.5281/zenodo.1486279 
1. dwca2parquet : linking preston to dwca
1. preston.acis.ufl.edu / ease deployment 
1. datastorage / infrastructure 

## Prior action items  
 1. Rsync data from preston.guoda.bio over to preston.acis.ufl.edu - serve this content, change where deeplinker http points to to this server, leave prestion...bio running the crawls for now 
1. Take linkrot analysis and figure out how to take the next step to describe this issue to people. Potentially pair this with an analysis of identifier changes from iDigBio. "Temporal changes in availability of and identifier usage in biodiversity datasets"  

## Action items 

Jorrit - work on use case related on building, analyzing and reconstructing biodiversity dataset graph.

Jorrit - write dwca2parquet such that Matt can used it for downstream parquet processing. For now, output should be hashes of parquet files there were generated. ? how to package and hash parquets with many partitions? suggest: tar . try and make things content-based, stripping datetime etc. 

Matt - Do the prior action items :) 
Matt - Start the record2identifier code using parquets from dwca2parquet


## Notes 

talk about use cases - 

Jose - ideal case: move towards biodiversity graph by joining on identifiers . pragmatic approach: try to find context /similarities to help link records, discover "edges" in the graph. iDigBio / GenBank - given a specimen records, find the relevant sequences in GenBank: try to capture more elaborate description of the general problem with iDigBio / GenBank . Involves record examination, processing large number of records. Starting use case might be investigating duplicated records: the easiest relationship - are records the same/duplicated/high similarity within a dataset. Moving from full similarity to partial similarity to get a sense of what indicates duplicate records. 

Matt - existing use cases selected on cross-dataset merges as well as working with known people. 

Matt - Consider detecting duplicate records across GBIF / iDigBio ? 

Jose - interesting use case, and from standpoint of progression, suggest to start with a single "dataset" or collection, like idigbio. 

Jorrit - related to tracking to changes networks of datasets - should we include a use case related to changes over time. 

Jose - longitudinal changes (over time) of records, datasets help to understand strategies to efficiently maintain an up-to-date version of a biodiversity knowledge graph. 

Jorrit - brings up 

Jose - "we are interested in usable biodiversity knowledge graphs", what makes them "usable"? - can we build a biodiversity graph? can we analyze them? can we evolve it over time? Important to have an efficient implementation for analysis and evolution.

Jose - focus on single use cases - and work through them. 

Jose - how to we capture the evolution of graph of datasets over time? how outdated the biodiversity data graph is getting? what is periodicity of the dataset updates? apply 


PIPELINE 1
A sample pipeline for updating a biodiversity knowledge graph

preston ls | dwca2parquet | records2identifiers | graphMerge

preston ls: output: list of hash urls 
dwca2parquet: output: list of base parquet folder URI ? 
records2identifiers: in: parquet of records, out: triple/quads of identifiers found in records 
graphMerge: in: triple/quads of identifiers, out: updated graph structure of relations between identifiers


PIPELINE 2
A sample pipeline for analyzing a biodiversity knowledge graph: detecting duplicates

preston ls | dwca2parquet | record2hashtree |  trees2forest | forest2similarity | similarities2identifiers | graphMerge

what does the hashtree look like for dwc occurrences? 

key1: value1 | key2: value2 | ... 

occcurenceId: 234lkn2n | scientificName: Gallus gallus domesticus | ...

hashtree - 
record root [supersuperhash] - { [superhash1], [superhash2], [superhash3], ... } 
- occurrence [superhash1] - { [hash1], [hash2], [hash3], ... } 
- taxa [superhash2] - { [hash1], [hash2], [hash3], ... } 

where hash = f(key1, value1)
and 
superhash = f(hash1, hash2, ...) 

the hash function can be a straight sha256 hash, but more interestingly, a more semantically relevant hash (e.g., Homo sapiens is more like Homo, then Gallus gallus is to Homo)

Desired hash function behavior: (hash1 - hash2) is proportional to a human's interpretation of (value1 - value2)








NOT what I would do:
    
    /srv/preston/archive/a/b/3/c/ab3c21383a82348/dwca.zip
                                                                              /taxa.parquet
                                                                             /occurrence.parquet
                                                                             
MAYBE:
preston ls | dwca2parquet | preston

/var/www/html/taxa.parquet

    /srv/preston/archive/a/b/3/c/ab3c21383a82348/dwca.zip (=data)
    /srv/preston/archive/f/4/3/1/f431a732626ccb33/taxa.parquet (=data)

echo "ab3c21383a82348" | dwca2parquet -o nquad/outputhash > output.nq

hash://sha256/f431a732626ccb33

multihash (ipfs) - M3ef431a732626ccb33

output.nq
<dwca2parquet> isA <softwareProgram>
<dwca2parquet> generated <f431a732626ccb33>
<f431a732626ccb33> derivedFrom <ab3c21383a82348>
<f431a732626ccb33> isA <dwc-taxa-type>
<f431a732626ccb33> hasFormat <parquet>

preston ls | dwca2parquet | preston put | select taxa-parquets  | preston get | record2identifier (has a context "merged graph" or "taxa graph") | preston put aka mergeGraph (= taxa graph) 

where select taxa-parquet is:
select ?taxa-parquet where { 
?taxa-parquet isA <taxa-type> .
 ?taxa-parquet format <parquet> .
}

"preston put" makes preston a laboratory, not just an observatory