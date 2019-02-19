previous notes https://github.com/bio-linker/organization/wiki/2019-02-12-Call-Notes 

## Date / Time 
26 Feb 2019 13:00 EST (Tue) 
video/voice @ https://appear.in/jhpoelen
notes @ https://pad.carpentries.org/collab 

## Attendees 
Jorrit, Jose, Icaro, Michael

 ## Agenda  
1. previous action items / updates (incl.  )
1. revisit preston https://github.com/bio-guoda/preston (updated diagrams)
1. revisit proposal https://www.nsf.gov/awardsearch/showAward?AWD_ID=1839201&HistoricalAwards=false and connect to Preston / GUODA infrastructure
1. use case review / short list (see https://github.com/bio-linker/organization/wiki )
1. May paper topic / schedule 2018-2020 
1. migration of data observatories to UFL servers (not too urgent)

## Previous Notes

Icaro - sent a diagram with algorithm about Preston. Suggest to add more introduction rather than jumping straight into the diagram. Some questions remain. Installed spark on my laptop, and able to integrate jupyter with spark. Next step to copy a parquet file locally . Blocked on running out of space. Still hoping to read Nickelson et al. Icaro shares diagram and a pseudo code to describe Preston. 

We reach consensus that the Sha256 calculated by Preston are useful for unique identifying content retrieved, but not as useful for detecting meaningful changes in registries and datasets. 

Jorrit - what is change? and how can we come with meaningful definitions of change. 

Michael - What should we keep track of? 

Icaro - Can we use Nickelson paper to determine which fields to keep track of? 

(more discussion around interesting use cases)

Icaro - expressed an interest in building a service to notify folks when new records are added.

Jorrit: sounds like the FreshData use case: https://github.com/bio-linker/organization/wiki https://github.com/bio-linker/organization/wiki/Use-Case---FreshData 

Michael - use the FreshData as a stepping stone project

Icaro - FreshData use case not too difficult to do, we can make it work, and publish on it relatively easy. 

Jorrit - current FreshData prototype consists of roughly three pieces: convert dwca to parquet, calculate list of recently added records by occurrenceId (https://github.com/bio-guoda/idigbio-spark - more specifically https://github.com/bio-guoda/idigbio-spark/blob/master/src/main/scala/OccurrenceCollectionGenerator.scala) , Web api https://github.com/bio-guoda/effechecka . See https://github.com/gimmefreshdata/freshdata/wiki/architecture for more information. 

Jorrit - consensus on using FreshData use case is a nice stepping stone to get familiar with commonly used datasets as well as a specific real-world use of the data. Question: how to organize and coordinate?

Icaro - first check pre-existing work related to FreshData. 

Jorrit - some experiments on getting data from https://github.com/bio-linker/organization/wiki/preston2spark

Collaborative Shopping list for Fresh Data Use Case - 

1. understand prior work and use case (<--- work on this first, Michael, Icaro)
2. get data into spark (Icaro, Jorrit)
3. pre-process all the data optimized for change detection (Michael)
4. generating the general change list
5. generate change list based on records of interest previously expressed by users (e.g., the diff)
6. provide links to access to the general and specific change lists (consider re-using https://gimmefreshdata.github.io ). 

Michael - eager to learn more about how folks use the available datasets. 

Michael - about the diagram - switch direction of usedBy to use . 

Jorrit - suggest Michael to make edits to https://github.com/bio-guoda/preston/blob/master/process.dot 

Michael - how to merkle trees fit in, what are established ways to structure data?

Jorrit - perhaps see merkle trees as a method to pre-process data for a specific use-case. 

## Previous Notes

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
1. (Michael, Icaro) - dig into existing work on fresh data use case
1. (Jorrit) - invites jen to next meeting to talk about the freshdata use case
1. (Icaro, Jorrit) - looks into ways to get preston data into spark
1. (Michael) - looks into ways to generate a pre-processed data optimized for change detection
1. (Michael / Icaro, ongoing) - will take a stab at improving the preston diagrams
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
