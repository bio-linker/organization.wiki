previous notes https://github.com/bio-linker/organization/wiki/2019-03-12-Call-Notes 

## Date / Time 
19 Mar 2019 13:00 EST (Tue) 

video/voice @ https://appear.in/jhpoelen

notes @ https://pad.carpentries.org/collab 

## Attendees 
Jorrit, Jose, Icaro, Michael

 ## Agenda  
1. previous action items / updates
1. short round of update
1. review FreshData use-case shopping list, things to do (see https://github.com/bio-linker/organization/wiki/Use-Case---FreshData )
1. revisit preston https://github.com/bio-guoda/preston (updated diagrams)
1. revisit proposal https://www.nsf.gov/awardsearch/showAward?AWD_ID=1839201&HistoricalAwards=false and connect to Preston / GUODA infrastructure
1. use case review / short list (see https://github.com/bio-linker/organization/wiki )
1. May paper topic / schedule 2018-2020 
1. migration of data observatories to UFL servers (not too urgent)

## Notes

Jose - catch up / share comments

Icaro - looked at jupyter notebook / some sha256 hashes coding / detect repetition by duplicate sha256 hashes / see https://github.com/bio-linker/change_tracker/blob/77bab673a42e0f9d72b3aa85d6980201f8993fc8/sha256_fields.ipynb / questions - if two records have the same values, are they the same specimen? how to identify identical records without relying on specific identifiers ? These questions connect to our "Fresh Data" use case. 

Jose - helps one track changes on the same record. Consider curiosity questions like: Can we have two records that have different triplets/occurrenceIDs, but are exactly are derived from the same specimen? Or another questions: what is the degree of similarily across all the records? For instance, is there a way to add a second term to a triplet (e.g., name of collector, scientific name) to make the uniqueness of the triplet more robust. What is the definition of identical records? 

Jose - re: degree of similarity - consider an list of hashes for each record that are generated from permutation of field values (e.g., hash using only single field value + hash using two field values . . .) . To establish a more continuous of degree of similarity (e.g., yes/no vs. 0.8 similar) 

Michael - from [Nicky Nicolson](https://www.kew.org/science/our-science/people/nicky-nicolson) et al. we know that contributor names  / scientific names are formatted differently. So, more processing is needed (e.g., entity resolution) is needed. A question - When do we look for the duplicates? 

Jorrit - mentioned MinHash as an alternative to calculate a more continuous degree of similarly.  

Icaro - we need to test our approaches on big scales as we consider similarly algorithm. 

Jorrit - can we define our (sub) goal as finding a suitable similarity algorithm.

Icaro - we need a way to identify one record from the other. 

Jose - suggests to go through the basics of identifiers - unique, immutable and not re-used. Find ways to detect combination of fields that satisfies the properties of identifiers. First compare similar things, then, proceed to find records that talk about similar topics (e.g, record A and record B both discuss Homo sapiens). 

Jorrit - duplicate records are highly similar records. 

Icaro - what are the fundamental terms rather than using "record". Creating identifier to calculate duplicates to see whether records overlap. 

Michael - should we even consider duplicate resolution or identifier generation.

Icaro - next steps - experiment with calculating the uniqueness of indivuals fields as well as uniqueness of combinations of individual fields (first with small dataset, then increase dataset size). Systematic way to detect individual fields, or combination of them fields, that have properties of identifiers. 

Michael - different kinds of records might have different kinds of useful combinations of fields that have properties of identifiers. For instance, dataset A might not have fields that data B uses to for identification purposes. Developed identification methods are/ maybe context specific. 

Icaro - if instutitions follow darwin core specifications, then they have to format values in specific ways (e.g., contributor string specification). iDigBio runs a process to normalize terms to "standardize" field values. 

Jorrit - Should we integrate these field value normalization algorithms into our analysis?

Jorrit - Open question: should we consider aggregated / annotated datasets (e.g., pre-processed iDigBio/GBIF datasets) as well as source data sets?

Michael - am going to look at Fresh Data use case / write up section on definitions 

Icaro - continuing to work on the hardware specs / purchasing and work with vendor to check compatibility. 

Gil et. al 2018. Use of globally unique identifiers (GUIDs) to link herbarium specimen records to physical specimens. https://doi.org/10.1002/aps3.1027

## Action Items
1. (Icaro, Nicolas, done) - HDFS / node storage capacity, see https://github.com/bio-guoda/guoda-services/issues/68 and  https://github.com/bio-guoda/guoda-services/issues/60
1. (Icaro, ongoing) prepare and sending email to Jose to suggest buying the drivers + motivation also mention risks are to stick with the current solution.
1. (Jorrit, done) - look into HDFS and see what can be deleted (short term), share some estimates from the preston archive . see https://github.com/bio-guoda/guoda-services/issues/68#issuecomment-469855815 and https://github.com/bio-guoda/guoda-services/issues/10#issuecomment-469849844 
1. (Icaro, ongoing) - inquire about backup strategy of iDigBio - are the HDFS files needed? see https://github.com/bio-guoda/guoda-services/issues/10#issuecomment-469849844 . Who is in charge of the backups for iDigBio? 
1. (Icaro, Michael, done) - share progress via a, about to be created, github repo in https://github.com/bio-linker . https://github.com/bio-linker/change_tracker (name changes are welcome!)
1. (Michael, done) - review techniques of content-addressed storage etc.
1. (Michael) get local spark installation + data
1. (Michael) attempt some distance metric to identify duplicates
1. (Michael) write a section on definitions of identifiers / similarity / duplicate records including reference to literature
1. (Icaro, ongoing) - ask Nicolas to share notes/map on cluster layout. 
1. (Icaro, Michael, done) - create a spec to make sure that we have enough compute / storage capacity for the next 2 years.
1. (Jorrit, done) - provide access to some sample data to be used for locally running spark, added pre-processed data to https://github.com/bio-guoda/preston-amazon 
1. (Michael, Icaro) - dig into existing work on fresh data use case
1. (Icaro, Jorrit, ongoing) - looks into ways to get preston data into spark
1. (Michael) - looks into ways to generate a pre-processed data optimized for change detection
1. (Michael / Icaro, ongoing) - will take a stab at improving the preston diagrams
1. (Jorrit, done) work on use case to detect zip files with identical content but different compression/ timestamp. 
1. (Icaro) check performance of calculating sha256 hashes using parquet files in GUODA and pyspark 
1. (Jose, ongoing) write document on how to use merkle-tree architecture to detect changes
1. (Matt/Icaro, ongoing) Add Icaro's ssh key as admin to servers - no done yet - ask Nicolas / Richard
1. (Matt, Jose will check) transfer ownership of deeplinker.bio to ACIS godaddy account 
1. (Matt, Icaro will check) Ask Richard and Nicolas to share inventory with Icaro when needed.
1. (Matt, Icaro will check) point to Icaro to documentation on how to access various admin UIs
1. (Icaro, ongoing) Rsync data from preston.guoda.bio over to preston.acis.ufl.edu - serve this content, change where deeplinker http points to to this server, leave prestion...bio running the crawls for now 
1. (Jorrit, ongoing) - write dwca2parquet such that Matt can used it for downstream parquet processing. For now, output should be hashes of parquet files there were generated. ? how to package and hash parquets with many partitions? suggest: tar . try and make things content-based, stripping datetime etc. 


## Previous Notes

Icaro - about HDFS sizing - https://github.com/bio-linker/change_tracker . https://github.com/bio-linker/change_tracker/commit/56910dd19ae8541d47149ba04b8bde5fcac4f69e#diff-65fe84d6d428a13025b726e1c7372f1d document that includes information about the setup . Conservative sizing estimates (double data) for next two years, ~17 TB of storage needed. Suggesting to look at cloudera or other distributions to make administration easier and more visual. 

Jorrit - suggested consider mesosphere as well as cloudera.  

Icaro - are still working on making it easier to maintain the cluster without having to wait for Nicolas. Prefer to do things independently. 

Michael - regarding duplicate detection - two phases to detect duplicates: first, compare all the records with a little data as possible, fast, but might include false positives. Second phase would be slower, but more accurate: only true positives. Having a distance metric associated to records hashes, so that you can sort by distance metric to discover similar records (nearest neighbor instead of cross-join). Raw data vs feature extraction based distance metric. Helps have homogenous data formats. Experimentation with data is needed to select distance metric. Currently busy with setting up a spark system and getting access to data. 

Icaro - collections are usually divided into separate fields (e.g., entomology, zoology), perhaps we can use that our advantage.

Michael - good idea to generalizability - best to have an algorithm detect fields that indicate . Perhaps think of ways to implement human-machine interaction so that a machine-learning algorithm can aks for human intuition to guide training and classification specifically for duplicate detection.

Jorrit - did a walkthrough of using spark in combination with preston - 

here's a history of the spark-shell commands - 

```
val someData = spark.read.parquet("data-processed/22/0f/220f6dd60ceba458c9b942e205675773d336ab3b0227e3fc04e7c854c85811ad/core.parquet")  someData.printSchema 
someData.select("`http://rs.tdwg.org/dwc/terms/kingdom`")  someData.select("`http://rs.tdwg.org/dwc/terms/kingdom`").distinct 
val uniqueKingdoms = someData.select("`http://rs.tdwg.org/dwc/terms/kingdom`").distinct
uniqueKingdoms.show(10)
val allData = spark.read.parquet("data-processed/*/*/*/core.parquet") 
allData.count 
val allData = spark.read.option("mergeSchema", "true").parquet("data-processed/*/*/*/core.parquet")
val mergedData = spark.read.option("mergeSchema", "true").parquet("data-processed/*/*/*/core.parquet") 
val allData = spark.read.parquet("data-processed/*/*/*/core.parquet")  mergedData.select("`http://rs.tdwg.org/dwc/terms/kingdom`") mergedData.select("`http://rs.tdwg.org/dwc/terms/kingdom`").distinct.show(10)  mergedData.write.parquet("core2.parquet") 
:quit  
:history
```



## Previous Notes 
Icaro - Nicolas located nodes 7-11 . Harddisk needs replacing. Need to reconsider configuration of the worker nodes and HDFS / distributed storage. 

Jorrit - suggest to turn off misbehaving node 9. 

Icaro - we should begin to the process in creating spec for storage and compute. Use the growth curve based on previous analysis for the next two years. Storage should be at least 40% free. 

Jorrit - the preston archive at https://preston.guoda.bio . 

Jorrit - added some more data to https://github.com/bio-guoda/preston-amazon . 

Jorrit - how to best format our data for analysis? example of how to select many files in spark https://github.com/bio-guoda/idigbio-spark/blob/a79e7377899a682d1cd5db5501572476b4bc1e5a/src/test/scala/bio/guoda/preston/spark/PrestonUtil.scala#L100 

Jorrit - to load many files in spark, you can do stuff like:

val df = spark.read.parquet.load("data/*/ab/*")

occurrence.txt
occurrence.tsv
occurrence.tab (names + locations + time etc)
taxa.tsv (names only)
meta.xml references the other files

Jorrit - how to make the preston data more easy to access? 

Icaro - in order to get started, we need a single file with data in it. Later, we can use fancy spark features  / code to do schema merging on all the files. We need to have a single, unified view on all the data. 

Michael - suggest to order the columns by alphabetical order when multiple columns are used. Two levels of search to detect uniqueness of records - a cheap and more expensive. Cheap: prioritize the ones that we expect to be more unique (e.g., record number, collector id). Promising columns can be selected using some statistic. 

Michael, PhD student for Jose - is interested in applying biodiversity data. Being able to make a program/system to detect relationships between datasets. 
Icaro - PhD student for Jose - HuManE project put together human and machine to extract information. Combining machine learning + crowd sourcing. 
Jen - beneficiary of GUODA, use case: connect people with new occurrence data of interest. For instance, notify me of new records related to grasshopper species appearing in Idaho. Another use case: monitor invader detectors, urban early detection, ports of entry, interested in coordinating monitoring newly introduced species. Prototype involved Washington DC area monitoring. Users in general - they all have their own needs, and have data sources in mind. They bring (smallish) data of interest from known entities, e.g., state offices, local non-profits, academic labs . 
Jose - in trying to detect new occurrences, what was the approach used? e.g., new data that was added to existing datasets, or look at changes in the existing versions of the datasets. 
Jen - datasets were added and update on irregular schedules and delta's were calculated. The notification would be triggered that includes any newly detected records that matched their queries. 
Jen - best parts were discovering of new use cases and new datasets when interesting with users. for instance, SciStarter wanted to show data needs to their citiizen science communities by publishing the *queries of interest* as well as the data. Use research queries to connect researchers with citizen scientists. Not only notification of new records, but also notification on queries including records from a specific data source --> data use notification. Citizen science community was quite to show data use to justify their project. Not just limited to citizen scientists. 
Jen - two general areas that were challenging - you have to have enough people looking for data/users to engage in story telling, user interactions: medium to long term goal to allow for this to happen. Another part: technology is hard enough to keep running over a long period of time. 
Jen - based on similar experiences - I'd start on a smaller scale, smaller datasets. The most successful use cases would not have needed GBIF / iDigBio, reducing the dataset from ~1B to 10M. 
Jose - interested in matters related to identifiers. Where there issues with re: identifiers ?
Jen - internal problem involved detecting unique records. 
Jorrit - DwCA - occurrenceId were used as a way to internally detect new records.
Jen - Taxonomic names - any project that aggregates occurrence records has the issue with taxonomic names. Some providers re-use taxonomic identifiers or have other ways to reconsiliate taxonomic names and ids. Taxa are more fluid that occurrence records. No clear taxonomic identification solution/scheme exists. 
Jose - we are interested in relating, of find relationships between, records even though no clear, or no, identifiers exist. Intuitively, relating records without identifiers make sense, and we are finding use cases will help us make this computable and concrete. Show relevance as well as provide insights on replacing/using/dealing with identifiers.
Jen - did you look at Nicky Nickelson's work on following the 'human' contributors to records. Another use case: place names (aka place names, locality)
Jorrit - project GeoLocate deals with locality -> coordinate problem. 
Jen - "cyborg" workflow with having machines asking humans for help make sense
Jose - having a record

Icaro - checked the fresh data site - little confusing - 

Icaro - cannot run queries on the cluster, contacted Nicolas about it. 

Icaro - checked the sha256 hash libraries - easy to use the library. I want to try with the "real" data. Need access to representative dataset . Checked Nicky's paper : what is the criteria they used to detect duplicates: collector, eventDate, recordNumber that the collector assigned. They selected the data that had all these fields defined, leaving all those without collector, eventData, recordNumber. So, the deduplication method does not work generally. Similar to the idea selecting some fields to help generate a unique identifier. An idea would be to experiment with which fields would unique identity specific records. Nicky paper - definition duplicate is related to the specimen sampled in the field, not the record. 

Michael - looked into the use cases, GUODA, no roadblock . 

Icaro - I like working with TSV files - easy to import into Python data frames. 

Jorrit - create sub-set of data

Michael - with sample data I can get familiar with data and processing technique. 

Icaco - with sample data I can create a python script to create hashes from several fields. Check which fields are the best indicators of uniqueness. 



