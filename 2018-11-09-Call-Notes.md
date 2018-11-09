copied from https://pad.carpentries.org/collab -

## Date / Time
9 November 2018
13:00 EST

## Attendees
Jorrit, Matt

## Agenda

1. linkrot analysis https://github.com/bio-guoda/preston/blob/master/analysis.md 
1. dataone observatory
1. preston.acis.ufl.edu / ease deployment
1. datastorage / infrastructure
1. use case review / short list
1. May paper topic / schedule 2018-2020

## Prior action items

## Action items

1. Rsync data from preston.guoda.bio over to preston.acis.ufl.edu - serve this content, change where deeplinker http points to to this server, leave prestion...bio running the crawls for now
1. Take linkrot analysis and figure out how to take the next step to describe this issue to people. Potentially pair this with an analysis of identifier changes from iDigBio. "Temporal changes in availability of and identifier usage in biodiversity datasets"



## Notes

About https://github.com/bio-guoda/preston/blob/master/analysis.md 

<url> <hasVersion> <contentHash>
<newContentHash> <hasPreviousVersion> <contentHash>

DataOne - Took 19 days to get ~ 100k EMLs with redundant copies. 1 eml / 5s . Downloaded the rdf logs from jenkins, but was unable to get the data.  

Jenkins server has a preston data folder from dataone job that needs to be synced some where 

Decided not to continue with packaging preston for debian apt, just stick with the running periodically documention

Rsyncing multiple instances of Preston and mergin data folders - would lose hexastore data since the results of a query (such as what the first scrape is) will be different depending on which version of the hashed question wins the rsync race.
see https://github.com/bio-guoda/preston/issues/8

For now decided to have active and passive nodes - only one node will crawl, rest will rsync that node (preston.acis is passive for now)
(Evaluate blockchain as a solution!)