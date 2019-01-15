Welcome to The Carpentries Etherpad!

This pad is synchronized as you type, so that everyone viewing this page sees the same text. This allows you to collaborate seamlessly on documents.

Use of this service is restricted to members of the Software Carpentry and Data Carpentry community; this is not for general purpose use (for that, try etherpad.wikimedia.org).

Users are expected to follow our code of conduct: https://docs.carpentries.org/topic_folders/policies/code-of-conduct.html

All content is publicly available under the Creative Commons Attribution License: https://creativecommons.org/licenses/by/4.0/

previous notes https://github.com/bio-linker/organization/wiki/2019-01-04-Call-Notes copied from 

## Date / Time 
15 Jan 2019 13:00 EST (Tue) 
video/voice @ https://appear.in/jhpoelen
notes @ https://pad.carpentries.org/collab

## Attendees 
Jorrit, Matt, Jose, Icaro

 ## Agenda  
1. What things does Jorrit use that he needs a replacement for Matt for
1. domain name maintenance migration (guoda.bio, deeplinker.bio)
1. hardware / servers / services at UFL  that need maintenance
1. identifity knowledge gaps / gaps that need closing
1. roles and responsibilities
1. data observatory update - iDigBio, GBIF, BioCASe, DataONE (http://archive.guoda.bio/view/Preston%20Jobs/ and preston.guoda.bio )
1. May paper topic / schedule 2018-2020 
1. migration of data observatories to UFL servers (not too urgent)
1. use case review / short list (see https://github.com/bio-linker/organization/wiki )
1. update analysis/ methods/ feature development (https://github.com/bio-linker/organization/wiki/dwca-diff and http://biscicol.blogspot.com/p/home.html and rsync methods and https://github.com/bio-guoda/preston/blob/master/analysis.md )

## Notes 

Jose - Matt's last day. 
Icaro - cannot access to servers yet
Matt - is going to add personal ssh key to said servers . Nicolas and Richard also currently have admin access.
Jose - my preference would be to have Matt provide Icaro access before the end of today. 
Matt - about server maintenance - Jenkins master was freed for inodes / HDFS is mostly full again, one HDFS node was down / https://github.com/bio-guoda/guoda-services/issues / Jupyter server seems to run forever / main maintanance is to make sure that disk have enough space / inodes. Main bottlenecks - storage space. Potential fix - stop making weekly copies of iDigBio 
Icaro - I'd like to know which data can be delete and which should be archived / backed-up . 
Matt - I clean out temporary files and old files. I've archived weekly iDigBio snapshots from HDFS to storage7.acis.ufl.edu .
Matt - next time I clean up the storage I'll put it in a ticket or otherwise document so that Icaro can reproduce.
Matt - HDFS should be fixed up by the end of today. The addition of monitoring of systems might help to proactively fix disk outages, service outages as they happens. 
Icaro - Are there more admin UIs in addition to jenkins. 
Matt - Mesos and Marathon is open / once you get to the port, you can administer. Mesos admin is used to kill jobs and frameworks. Marathon to deploy the effechecka API or other long running processes. Jupyter has an admin UI . This admin UI is mainly used to kill notebooks that have been left open.
Jose - (to Matt) have you made a mapping to which machine hosts what server? 
Matt - Yes. Physical machine are in the "inventory" (google spreadsheet) and virtual machines are available through VM Management interfaces. 
Jorrit - Who's managing the hardware? 
Matt - For the time being, Nicolas and Richard maintain hardware and have access to the inventory spreadsheet . 

Matt - guoda.bio is owned by acis / idigbio at gandi / deeplinker.bio is currently owned by Matt via GoDaddy. 
Jose - moving domains to acis sounds like a good plan 
Icaro - I haven't worked with Jenkins, Apache Spark, Mesos and Marathon. I have some experience with HDFS and a little with Jupyter. Can you give me some example of how to run examples on how to use the existing infrastructure? I'd like have a starting point with explicit examples. 
Jose - suggest to include another student in these meetings 

## Previous Notes
Services that currently running at UFL

1. http://archive.guoda.bio - jenkins master / 3-workers - managed by Matt.  (jenkins.acis.ufl.edu). 
2. apache spark / hdfs / mesos cluster / marathon - 12 nodes managed by Matt (mesos[1-12].acis.ufl.edu). 
3. jupyter server - 1 node virtual machine for running notebooks and in-browser terminals (idb-jupyter1.acis.ufl.edu)
4. under construction preston server ~ data observatory specific to biodiversity datasets (preston.acis.ufl.edu)
5. ssh2.acis.ufl.edu for ssh terminal server for folks outside of UFL
6. NFS server that backs preston install, stores the actual repository of observed data (storage10.acis.ufl.edu) running ZFS file system

## Action Items
1. (Matt) Add Icaro's ssh key as admin to servers
1. (Matt) transfer ownership of deeplinker.bio to ACIS godaddy account 
1. (Matt) Ask Richard and Nicolas to share inventory with Icaro when needed.
1. (Matt) add Icaro, Jorrit as Jupyter admin
1. (Matt) point to Icaro to documentation on how to access various admin UIs
1. (Jorrit) point Icaro to some example that use the technology stack 
1. (Jorrit) Re-iterate the proposal for next time / 
1. (Jorrit) Add Icaro as a jenkins admin user
1. (Icaro) Change iDigBio jobs http://archive.guoda.bio/view/GUODA%20Data%20Jobs/job/iDigBio_Parquet_from_Elastic_Search/ 
and 
http://archive.guoda.bio/view/GUODA%20Data%20Jobs/job/iDigBio_Media_Parquet_from_Elasticsearch/ to run every 3 months 
1. (done) Add Icaro as admin to github orgs (https://github.com/bio-linker https://github.com/bio-guoda ) - Invited 1/4/2019 as owner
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

