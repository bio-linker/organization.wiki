Welcome to The Carpentries Etherpad!

This pad is synchronized as you type, so that everyone viewing this page sees the same text. This allows you to collaborate seamlessly on documents.

Use of this service is restricted to members of the Software Carpentry and Data Carpentry community; this is not for general purpose use (for that, try etherpad.wikimedia.org).

Users are expected to follow our code of conduct: https://docs.carpentries.org/topic_folders/policies/code-of-conduct.html

All content is publicly available under the Creative Commons Attribution License: https://creativecommons.org/licenses/by/4.0/

previous notes https://github.com/bio-linker/organization/wiki/2018-11-16-Call-Notes 

https://pad.carpentries.org/collab

## Date / Time 
30 November 2018 13:00 EST  
@ https://appear.in/jhpoelen

## Attendees 
Jorrit, Matt

 ## Agenda  
1. use case review / short list 
1. May paper topic / schedule 2018-2020  
1. dwca2parquet : linking preston to dwca - put this on idb-jupyter1 for Jen to use https://github.com/bio-guoda/guoda-services/issues/62
1. preston.acis.ufl.edu / ease deployment 
1. datastorage / infrastructure 
1. how to expand dwca into files, rows, data elements

## Prior action items  
 1. Rsync data from preston.guoda.bio over to preston.acis.ufl.edu - serve this content, change where deeplinker http points to to this server, leave prestion...bio running the crawls for now 
1. Take linkrot analysis and figure out how to take the next step to describe this issue to people. Potentially pair this with an analysis of identifier changes from iDigBio. "Temporal changes in availability of and identifier usage in biodiversity datasets"  
Jorrit - work on use case related on building, analyzing and reconstructing biodiversity dataset graph.

Jorrit - write dwca2parquet such that Matt can used it for downstream parquet processing. For now, output should be hashes of parquet files there were generated. ? how to package and hash parquets with many partitions? suggest: tar . try and make things content-based, stripping datetime etc. 

Matt - Do the prior action items :) 
Matt - Start the record2identifier code using parquets from dwca2parquet

## Action items 



## Notes 

About dwca2parquet - singularity -  on jupyter.guoda.bio to make it easy to run "big" things into simple commandline tool . Matt: make sense to put it into the jupyter db server. Limitation: resource bandwidth. Jorrit is running "singularity version 3.0.1-57.gdae3bf7e" .

Matt: preston not yet revisited - all the storage has been filled up everywhere, so need to work on that. Jorrit: no urgency, Preston's iDigBio/GBIF/BioCASe tracker takes < 20% of 1TB available on current servers (one at data.carlboettiger.info / preston.guoda.bio <-- most complete ). Blocks on setting up preston: how to merge things and storage.  Jorrit automated the registration of hashes with hash-archive as systemd scripts in github.com/bio-guoda/preston/ ... deb/lib/systemd/system/preston-registration.service timer.  

Jorrit: experimented with internet archive: the internet archive doesn't really like big collections with small files (# files >100k; files size ranges tens of bytes to tens of GB) . We probably need some tar / zip or tweak things endlessly. Matt: comes back to slicing - need to know what the optimal sharding pattern is. 

Jorrit: different kind of data need different kind of change detection mechanisms. Matt: if you can't diff two dwca . We need to propertly align data to detect changes. 

Jorrit: second insight - content hashes of gzip compressed / zip archive does not support reproducible workflows. Should we calculate the hashes of the uncompressed data in the archive? Matt: related issue similar what is the etag of a json file - solution: order json with specific rules before calculating hashes. 

Jorrit/Matt: dwca -> files -> row -> data element (row/column pair) -> values (individual cell/column values) .  Example: idigbio-dwca.zip -> meta.xml (no change), occurrence.txt (changed yes-no), data element (1% changed), out of that 1%, only 5% of all values changed (e.g., time stamp, value in genus changed). idigbio-dwca from Oct 2018 overlaps 99.5% with Nov 2018, and, by the way, we only store the differences and we can reproduce the archives from that. Matt: previously did - restore last mod date, last mod dates more recent to detect deletes and adds across versions. Jorrit: coming up with dwca diff method provides us with a way to 1. detects changes in a non-binary way, 2. to reconstruct / reproduce dwca files without being contrained to limitations of zip / gzip, row/column ordering, meta.xml specifics. With 2. we can reconstruct the past from parquet files making for an efficient way to store all the data. In addition, with 2. we can reconstruct individual dwca source files from an aggegated collection of nquads. individual -> aggregate -> individual reproducibly. Matt: decompose all the things into a collection into statements / triples. Mat: we have transformed our problem from a find identifiers in biodiversity data to a technical changes to efficient diff and compress biodiversity data. Matt: write some code that does it. Jorrit: what is "it"? Matt: contruct a program take takes in two or more dwca and achieve maximum increase in uniqueness (e.g., given three statement in one file, with overlapping two statements from another file: make source explicit), allowing the the original dwca to be constructured from the aggegrate. 

echo -e "dwca1.zip\ndwca2.zip" | dwca2triple | a list of "data" triples + a graph of provenance via content hashes

echo -e "dwca1.zip\ndwca2.zip" | dwca2hash | list of dwca hashes 

Output of dwca2triple:
triple1: cat chases mouse
triple2: mouse runs from cat
triple1 derived from row1
row1 derived from file1
file1 derived from dwca1
triple2hash(triple1) derivedFrom dwca2hash(s1)
triple2hash(triple1) derivedFrom dwca2hash(s2)
triple2hash(triple2) derivedFrom dwca2hash(s4)

from this, can reconstruct equivalent (not identical) dwca files:

cat all-the-data | triple2dwca | (produces a list of original sources)

hash1.zip with dwca-diff hash1.zip dwca1.zip == 0
hash2.zip with dwca-diff hash2.zip dwca2.zip == 0

whereas sha256sum hash1.zip <> sha256sum dwca1.zip  might happen.
 
 Output of sort | uniq -c: 
 Resulting data structure:
     
     [ {"value": triple1, "sources": [s1, s2]},
     { "value": triple2, "sources": [s4]}
     ]
         

How does this related to our use cases: freshdata / effechecka use case? GenBank 

Prior art? http://biscicol.blogspot.com/

https://nsf.gov/awardsearch/simpleSearchResult?queryText=BiSciCol
https://github.com/biscicol/triplifier
