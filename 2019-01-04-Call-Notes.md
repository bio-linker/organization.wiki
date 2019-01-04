Welcome to The Carpentries Etherpad!

This pad is synchronized as you type, so that everyone viewing this page sees the same text. This allows you to collaborate seamlessly on documents.

Use of this service is restricted to members of the Software Carpentry and Data Carpentry community; this is not for general purpose use (for that, try etherpad.wikimedia.org).

Users are expected to follow our code of conduct: https://docs.carpentries.org/topic_folders/policies/code-of-conduct.html

All content is publicly available under the Creative Commons Attribution License: https://creativecommons.org/licenses/by/4.0/

previous notes https://github.com/bio-linker/organization/wiki/2018-11-30-Call-Notes 

## Date / Time 
4 Jan 2019 13:00 EST  
@ https://appear.in/jhpoelen

## Attendees 
Jorrit, Matt, Jose, Icaro

 ## Agenda  
1. What things does Jorrit use that he needs a replacement for Matt for
1. domain name maintenance migration (guoda.bio, deeplinker.bio)
1. github organizations
1. hardware / services at UFL 
1. roles and responsibilities
1. data observatory update - iDigBio, GBIF, BioCASe, DataONE (http://archive.guoda.bio/view/Preston%20Jobs/ and preston.guoda.bio )
1. migration of data observatories to UFL servers (not too urgent)
1. use case review / short list (see https://github.com/bio-linker/organization/wiki )
1. update analysis/ methods/ feature development (https://github.com/bio-linker/organization/wiki/dwca-diff and http://biscicol.blogspot.com/p/home.html and rsync methods and https://github.com/bio-guoda/preston/blob/master/analysis.md )
1. May paper topic / schedule 2018-2020 

## Notes 

Services that currently running at UFL

1. http://archive.guoda.bio - jenkins master / 3-workers - managed by Matt, Jorrit has admin no access (jenkins.acis.ufl.edu).  - Ask Jorrit about inodes
2. apache spark / hdfs / mesos cluster - 12 nodes managed by Matt, Jorrit has no admin access (mesos[1-12].acis.ufl.edu). 
3. jupyter server - 1 node virtual machine for running notebooks and in-browser terminals (idb-jupyter1.acis.ufl.edu)
4. under construction preston server ~ data observatory specific to biodiversity datasets (preston.acis.ufl.edu)
5. ssh2.acis.ufl.edu for ssh terminal server for folks outside of UFL

## Action Items
1. Add Icaro as admin to github orgs (https://github.com/bio-linker https://github.com/bio-guoda ) - Invited 1/4/2019 as owner
1. Matt to point/update basic system diagram see Thessen et al. 2018 https://doi.org/10.7717/peerj-cs.164 
1. Jorrit schedule meeting for Tues 1p EST - starting Jan 15th weekly
1. Invitation for Icaro feedback on early analysis: https://github.com/bio-guoda/preston/blob/master/analysis.md 

## Prior action items  

 1. Rsync data from preston.guoda.bio over to preston.acis.ufl.edu - serve this content, change where deeplinker http points to to this server, leave prestion...bio running the crawls for now 
1. Take linkrot analysis and figure out how to take the next step to describe this issue to people. Potentially pair this with an analysis of identifier changes from iDigBio. "Temporal changes in availability of and identifier usage in biodiversity datasets"  
Jorrit - work on use case related on building, analyzing and reconstructing biodiversity dataset graph.

Jorrit - write dwca2parquet such that Matt can used it for downstream parquet processing. For now, output should be hashes of parquet files there were generated. ? how to package and hash parquets with many partitions? suggest: tar . try and make things content-based, stripping datetime etc. 

Matt - Do the prior action items :) 
Matt - Start the record2identifier code using parquets from dwca2parquet

## Action items 

## Notes 

1. Dependancies on Matt
  1. Management of Mesos cluster, HDFS, Jupyter service, Jenkins service (archive.guoda.bio/jenkins.acis.ufl.edu)
  1. Deployment of Preston at ACIS
  
  


