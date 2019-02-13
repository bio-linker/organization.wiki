Welcome to The Carpentries Etherpad!

This pad is synchronized as you type, so that everyone viewing this page sees the same text. This allows you to collaborate seamlessly on documents.

Use of this service is restricted to members of the Software Carpentry and Data Carpentry community; this is not for general purpose use (for that, try etherpad.wikimedia.org).

Users are expected to follow our code of conduct: https://docs.carpentries.org/topic_folders/policies/code-of-conduct.html

All content is publicly available under the Creative Commons Attribution License: https://creativecommons.org/licenses/by/4.0/

previous notes https://github.com/bio-linker/organization/wiki/2019-02-05-Call-Notes 

## Date / Time 
12 Feb 2019 13:00 EST (Tue) 
video/voice @ https://appear.in/jhpoelen
notes @ https://pad.carpentries.org/collab 

## Attendees 
Jorrit, Jose, Icaro, Michael

 ## Agenda  
1. previous action items / infrastructure update
1. revisit preston https://github.com/bio-guoda/preston (updated diagrams)
1. revisit linkrot  / content drift analysis https://github.com/bio-guoda/preston/blob/master/analysis.md#content-drift
1. data observatory update - iDigBio, GBIF, BioCASe, DataONE (http://archive.guoda.bio/view/Preston%20Jobs/ and preston.guoda.bio )
1. update on Merkle-tree-based implementation of change detection in datasets 
1. consider https://en.wikipedia.org/wiki/MinHash for fast similarity computation across datasets
1. revisit proposal https://www.nsf.gov/awardsearch/showAward?AWD_ID=1839201&HistoricalAwards=false 
1. revisit guoda http://guoda.bio https://peerj.com/articles/cs-164/ 
1. revisit our use cases https://github.com/bio-linker/organization/wiki 
1. May paper topic / schedule 2018-2020 
1. migration of data observatories to UFL servers (not too urgent)
1. use case review / short list (see https://github.com/bio-linker/organization/wiki )
1. update analysis/ methods/ feature development (https://github.com/bio-linker/organization/wiki/dwca-diff and http://biscicol.blogspot.com/p/home.html and rsync methods and https://github.com/bio-guoda/preston/blob/master/analysis.md )


## Notes

Icaro - used Spark is several ways - jupyter, terminal - was able to login to jupyter.idigbio.org server, and able to restart. Been experimenting with Sha256 calculations of rows in parquet files. Having some issues with handling entire rows. Was able to query via sql , and am hoping to use dataframes instead. Work in progress. Also went through the Preston readme.  
>>> df2.withColumn("row_sha2", sha2(concat_ws("||", *df2.columns), 256)).show(truncate=False)
Error:   org.apache.spark.sql.AnalysisException: cannot resolve '`http://rs.gbif.org/terms/1.0/gbifID`' given input columns: 

Jorrit - suggests to develop spark locally using smaller datasets, go over after meeting

Jose - suggest to take Icaro's suggestion to use UML, sequence diagram, entity diagrams. 

Michael / Icaro - will take a stab at improving the preston diagrams

Jose - for next meeting: suggest to talk about data connectedness and how preston fits in.  

Jorrit - suggest to use RDD and reduce by to concatenate row values 

Icaro - suggests to look at Entity resolution of collectors - Also, which fields can be populated, or inferred from prior knowledge. 

Jorrit - suggest to review use cases  https://github.com/bio-linker/organization/wiki and reflect on how this related to your research questions re: Humane project . https://github.com/bio-linker/organization/wiki/Use-Case-Identification-of-individuals-for-attribution . and how this connects to the project proposal https://www.nsf.gov/awardsearch/showAward?AWD_ID=1839201&HistoricalAwards=false .

Jorrit - suggests to Icaro and Michael to familarize with running preston (e.g., https://github.com/bio-guoda/preston-amazon ) within context of proposed pipeline: preston --> import into spark --> do analysis / integration . 

## Action Items
1. (Michael / Icaro) - will take a stab at improving the preston diagrams
1. (Jorrit, done) share Nicky's PhD work - https://github.com/bio-linker/organization/wiki/Use-Case---Tracking-Specimen-As-Research-Objects
1. (Jorrit, ongoing) continued preston architecture, specifically around modeling of the biodive graph
1. (Jorrit) work on use case to detect zip files with identical content but different compression/ timestamp. 
1. (Icaro) check performance of calculating sha256 hashes using parquet files in GUODA and pyspark 
1. (Jose, ongoing) write document on how to use merkle-tree architecture to detect changes
1. (Matt/Icaro, ongoing) Add Icaro's ssh key as admin to servers - no done yet - ask Nicolas / Richard
1. (Matt, Jose will check) transfer ownership of deeplinker.bio to ACIS godaddy account 
1. (Matt, Icaro will check) Ask Richard and Nicolas to share inventory with Icaro when needed.
1. (Matt, Icaro will check) point to Icaro to documentation on how to access various admin UIs
1. Invitation for Icaro feedback on early analysis: https://github.com/bio-guoda/preston/blob/master/analysis.md 
1. Rsync data from preston.guoda.bio over to preston.acis.ufl.edu - serve this content, change where deeplinker http points to to this server, leave prestion...bio running the crawls for now 
1. (Jorrit, ongoing) - write dwca2parquet such that Matt can used it for downstream parquet processing. For now, output should be hashes of parquet files there were generated. ? how to package and hash parquets with many partitions? suggest: tar . try and make things content-based, stripping datetime etc. 
