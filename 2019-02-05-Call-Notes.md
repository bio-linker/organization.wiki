previous notes https://github.com/bio-linker/organization/wiki/2019-01-29-Call-Notes 

## Date / Time 
5 Feb 2019 13:00 EST (Tue) 

video/voice @ https://appear.in/jhpoelen

notes @ https://pad.carpentries.org/collab 

## Attendees 
Jorrit, Jose, Icaro, ?

 ## Agenda  
1. previous action items / infrastructure update
1. revisit linkrot analysis
1. revisit preston https://github.com/bio-guoda/preston 
1. data observatory update - iDigBio, GBIF, BioCASe, DataONE (http://archive.guoda.bio/view/Preston%20Jobs/ and preston.guoda.bio )
1. update on Merkle-tree-based implementation of change detection in datasets
1. revisit proposal https://www.nsf.gov/awardsearch/showAward?AWD_ID=1839201&HistoricalAwards=false 
1. revisit guoda http://guoda.bio https://peerj.com/articles/cs-164/ 
1. revisit our use cases https://github.com/bio-linker/organization/wiki 
1. May paper topic / schedule 2018-2020 
1. migration of data observatories to UFL servers (not too urgent)
1. use case review / short list (see https://github.com/bio-linker/organization/wiki )
1. update analysis/ methods/ feature development (https://github.com/bio-linker/organization/wiki/dwca-diff and http://biscicol.blogspot.com/p/home.html and rsync methods and https://github.com/bio-guoda/preston/blob/master/analysis.md )

## Notes

Icaro - goes over dwca2parquet in spark - parquet is columnar format with dwca terms columns . schema merging, data unified using dwca terms. 

Jorrit - makes an attempt to explain preston using preston.guoda.bio with github.com/bio-guoda/preston-amazon . Jose suggested to rename the term "bioversity graph" to something more precise like: "graph of history of a collection of biodiversity datasets". Also, suggested to make a process diagram to document the preston crawl process in time. 

Jose - I am interested to see how rsync related is to a merkle tree diagram type approach to detect changes. Where does rsync come in as part of the preston process?

Jorrit - I use rsync to make mirrors of preston data directories. Preston data directories contain the copies of dataset versions and crawl histories. As far as I know, networks like GBIF and iDigBio do no support ways to rsync datasets directly from their infrastructure. 

On a side note, Icaro and Jorrit found out that columns names like "http://rs.tdwg.org/dwc/terms/recordedBy" should be escaped by back-ticks ("`"):

```console
df = spark.read.parquet('/guoda/data/gbif-idigbio.parquet')                                                                    
df.createOrReplaceTempView('vista')                                                                                            
spark.sql('select `http://rs.tdwg.org/dwc/terms/recordedBy` from vista').show(10)
+---------------------------------------+                                                                                          
|http://rs.tdwg.org/dwc/terms/recordedBy|                                                                                          
+---------------------------------------+                                                                                          
|                                   null|                                                                                          
|                                 MN DNR|                                                                                          
|                                   null|                                                                                          
|                         Brown, Rebecca|                                                                                          
|                                   null|                                                                                          
|                            Weakley, A.|                                                                                          
|                                   null|                                                                                          
|                                   null|                                                                                          
|                                   null|                                                                                          
|                                   null|                                                                                          
+---------------------------------------+                                                                                          
only showing top 10 rows 
```


## Previous Notes

Icaro - requested admin access to servers to Nicolas. contact with jorrit about linkrot analysis, updated the documentation to in the https://github.com/bio-guoda/preston/blob/master/analysis.md . Also checked the into the idigbio backup jobs. Reviewed the Merkle-tree diffs proposal - run sha-2 over data performance? / size of everything ? / . Curious about data policy, volume of idigbio - gbif . 
Entire datasets occupy ~120 GB. Downloaded in < 1 week.
1 Billion records (GBIF + iDigBio)

Jorrit - minhashing -> calculating similarities between sets of things and getting into distance metrics. Also see, Mining of Massive Datasets - Jure Leskovec, Anand Rajaraman, Jeffrey D. Ullman . Uses methods like Jaccard similarity metrics. Especially 3.3 Minhashing and Jaccard Similarity. 

Icaro - Merkle-tree sound elegant for comparing diffs. How feasible is it? 

Jose - see specific implementation of "fast-merkle tree" via wikipedia. Rsync is an approach to detect difference between files.

Jorrit - mapping by preston for hashes - sha256:/abcdef --> file:ab/cd/ef/abcdef/data . Data observatories are kept in sync using rsync .

Jose - rsync is doing the work for us - files are very big - one might wish to dig deeper into files if they are different. Why do we need a merkle tree if we have rsync? What is our use case? Which case of "what is different" can be covered by rsync + content-based storage by preston?  

Jorrit - work on use case - detect zip files that have the same content, but differ only in archiving details (e.g., compression, timestamps) rather than content. 

Jose - need more insight on how data is stored.

Icaro - how does parquet help to merge the different DWCA from idigbio / gbif network? 

Jorrit - take a dwca zip, run dwca2parquet to run parquet file, put it into hdfs

Icaro - I'd like to play with dcwa files -> parquet files for dwca files, check time it take to run the sha256 single row. Check the visibility of the merkle-tree approach. Where can I find those parquet files? 

Jorrit - go to jupyter.idigio.org / new terminal / pyspark  . In pyspark: 
    df = spark.read.parquet("/guoda/data/gbif-idigbio.parquet/") 
    df.count() # counting  

the program that translates dwca2parquet - https://github.com/bio-guoda/idigbio-spark 

Jose - goes over the EAGER proposal. step 1. identify data sources 2. connect data available via data sources 3. figure out ways to maintain the connections - knowledge graph is a dynamic entity . In practical terms - started leveraging Preston, an pre-existing tool. Started a conversation: started to infer on a unit of data. (dataset or record set, record). Preston (currently) deals with datasets as units of data. Personally interested in digging into the record level unit. 

Jose - ask the question: which records have changed for dataset x over time y . An efficient search - use a merkle trees - hash of hashes to detect changes. A treelike structure of hashes. Compare the tree of hashes - only traverse down the node that are different. What specific record changed without going through all the records? Start with the history of changes for a specific dataset. 

Icaro - store delta's (incrementals) to easier detect changes and maintain storage infrastructures. 

Jose - use case: user only interested in tracking a specific kind of fish . Build merkle trees that are taxon specific . Replicate this approach that is based on this preston-like hash-based way of structuring the data, we can do it for whatever taxon. Notify me when the you find a new record in south america for this species. An event-driven web changes propagrated to the end-users. 

Jose - suggest to make a high-level architecture document for the merkle-tree change detection mechanism. Preston service can be extended to include the record level. Generate universal knowledge web . A specific version for an individual researcher would provide a filtered view of this using merkle-trees specific to research questions. 

Jose - show variation in kind of records related to a specific taxonomic group. How the records change over time? 

## Previous Notes
Services that currently running at UFL

1. http://archive.guoda.bio - jenkins master / 3-workers - managed by Matt.  (jenkins.acis.ufl.edu). 
2. apache spark / hdfs / mesos cluster / marathon - 12 nodes managed by Matt (mesos[1-12].acis.ufl.edu). 
3. jupyter server - 1 node virtual machine for running notebooks and in-browser terminals (idb-jupyter1.acis.ufl.edu)
4. under construction preston server ~ data observatory specific to biodiversity datasets (preston.acis.ufl.edu)
5. ssh2.acis.ufl.edu for ssh terminal server for folks outside of UFL
6. NFS server that backs preston install, stores the actual repository of observed data (storage10.acis.ufl.edu) running ZFS file system

## Action Items
1. (Jorrit) propose "linear graphs" of dataset history and share with Jose / Icaro to better communicate what preston captures
1. (Jorrit, done) share sparql queries related to linkrot analysis with Icaro
1. (Jorrit, ongoing) continued preston architecture, specifically around modeling of the biodive graph
1. (Jorrit) work on use case to detect zip files with identical content but different compression/ timestamp. 
1. (Icaro) check performance of calculating sha256 hashes using parquet files in GUODA and pyspark 
1. (Jose, ongoing) write document on how to use merkle-tree architecture to detect changes
1. (Matt/Icaro, ongoing) Add Icaro's ssh key as admin to servers - no done yet - ask Nicolas / Richard
1. (Matt, Jose will check) transfer ownership of deeplinker.bio to ACIS godaddy account 
1. (Matt, Icaro will check) Ask Richard and Nicolas to share inventory with Icaro when needed.
1. (Matt, done) add Icaro, Jorrit as Jupyter admin
1. (Matt, Icaro will check) point to Icaro to documentation on how to access various admin UIs
1. (Jorrit, done) point Icaro to some example that use the technology stack 
1. (Jorrit, done) Re-iterate the proposal for next time / 
1. (Jorrit, done) Add Icaro as a jenkins admin user
1. (Icaro, done) Change iDigBio jobs http://archive.guoda.bio/view/GUODA%20Data%20Jobs/job/iDigBio_Parquet_from_Elastic_Search/ 
and 
http://archive.guoda.bio/view/GUODA%20Data%20Jobs/job/iDigBio_Media_Parquet_from_Elasticsearch/ to run every 3 months 
1. (done) Add Icaro as admin to github orgs (https://github.com/bio-linker https://github.com/bio-guoda ) - Invited 1/4/2019 as owner
1. Matt to point/update basic system diagram see Thessen et al. 2018 https://doi.org/10.7717/peerj-cs.164 
1. Jorrit schedule meeting for Tues 1p EST - starting Jan 15th weekly
1. Invitation for Icaro feedback on early analysis: https://github.com/bio-guoda/preston/blob/master/analysis.md 
1. Rsync data from preston.guoda.bio over to preston.acis.ufl.edu - serve this content, change where deeplinker http points to to this server, leave prestion...bio running the crawls for now 
1. Take linkrot analysis and figure out how to take the next step to describe this issue to people. Potentially pair this with an analysis of identifier changes from iDigBio. "Temporal changes in availability of and identifier usage in biodiversity datasets"  
Jorrit - work on use case related on building, analyzing and reconstructing biodiversity dataset graph.

Jorrit - write dwca2parquet such that Matt can used it for downstream parquet processing. For now, output should be hashes of parquet files there were generated. ? how to package and hash parquets with many partitions? suggest: tar . try and make things content-based, stripping datetime etc. 

Matt - Do the prior action items :) 
Matt - Start the record2identifier code using parquets from dwca2parquet

