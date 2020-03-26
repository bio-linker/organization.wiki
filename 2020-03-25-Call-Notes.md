previous notes https://github.com/bio-linker/organization/wiki/2020-03-18-Call-Notes 

## Date / Time 
25 Mar 2020 14:00 EST (Wed) 

video/voice @ https://ufl.zoom.us/j/389577723 (meeting ID: 389-577-723)

notes @ https://pad.carpentries.org/collab 

## Attendees 
Jorrit, Michael, Jose 

 ## Agenda  
1. previous action items 
1. Infrastructure commitments / update (e.g., DwC-A corpus, Preston observatories, performance, deeplinker domain migration, https://linker.bio instead of https://deeplinker.bio ) (Come up with infrastrure shopping list + proposals to do "cloud" service instead of hosting machines at ACIS.) 
1. Plan conference agenda, abstract submission and attendance
      * SPNCH Edinburgh June 2020 - (deadline passed, abstract submitted)

    * (cancelled) TDWG-summit Sept 2020 (deadline March 31 2020, ) 

    * virtual Digital Data in Biodiversity Research (June 2020, deadline 24 April 2020) 

1. update on R package related to "preston" content tracking: https://github.com/cboettig/contenturi .
1. paper #2: "Toward Reliable Digital Natural History Specimen Object References" - Connect NSid / Digital Specimen Object to our research questions
1. update on paper #1 "Toward Reliable Biodiversity Dataset References" 
1. Define research activities/goals for spring 2020 (e.g., NSid, paper on digital specimen referencing)
1. Discuss follow-up grant opportunities


## Action Items
1. (Michael, done) - publish 10 Feb 2020 presentation to iDigBio folks on OSF. 
1. (Jorrit/Michael, ongoing) - add support for recording RSS parse activities in provenance log (new feature)
1. (Michael, ongoing) - regenerate figures after applying patch (?) / if the overlap iDigBio registered data with GBIF, we can patch the provenance logs. If not, we might have to consider to drop the figure or exclude period July-October 2019.
1. (Michael, done) - add a new feature request to allow online-enable reprocessing of preston provenance logs
1. (Jose, Michael, Jorrit, ongoing) What is needed to redo the "Toward Reliable ..." paper so that it applies to individual digital specimen object? Can we write a paper "Toward Reliable Digtal specimen object references" ? Use https://drive.google.com/drive/folders/1WErBo2AJSC8GrY43PnciEcN8hq7Fds2N?usp=sharing to share ideas.
1. (Jorrit, ongoing) NSF directorates / programs for future grants
1. (Jose, done) to look into the travel budget and see whether either Jorrit can attend Digital Data in Biodiversity research.
1. (Jorrit, done) - look into using Jetstream for our large scale computation needs
1. (Michael, ongoing) - implement activity tracking in Preston
1. (Jose, ongoing) - author and share a 2-pager "mindshare" with Bill at NSF
1. (Michael, Jorrit, Jose) - to share candidate titles for talks at TDWG and/or Digital Data
1. (Michael, Jorrit) - look into blocking methods appropriate for dwca datasets / records
1. (Jose) - organize a meeting with Deb to hash out the SPNHC abstract

## Notes

Jose - open biodiversity analytics and machine intelligence (Sobami) is code name for the infrastructure hosted at UF ACIS / meant to collaborate / system for . What are minimum requirements for EAGER perspective?

Michael - shared https://github.com/bio-linker/organization/wiki/compute-environments ~ 1TB of preston archives, and ~1TB scratch space. 

Jose - suggest to double / triple estimates. 

Michael - with GUODA we had ~ 2TB to use. This was only for DwC-A , excluded DataONE BHL etc. 

Jorrit - more memory and faster disk access would be good. Main concern with new system -- who's going to maintain it?

Jorrit - even though we have new system, we can still reuse our tests and scripts written for GUODA

Jose - current primary requirement for carrying over existing scripts is having Spark

Jorrit - Jenkins allowed things like Effechecka to run, but also allowed collaborators to schedule/configure/maintain/execute jobs for their own purposes. Jenkins isn't mandatory, but a requirement for SOBAMI should be some job scheduler like Jenkins

Jose - our team has some security concerns with aspects of Jenkins

Jorrit - would be very nice to be able to scale down the software stack to run on our own personal computers so we can develop jobs locally, on small datasets, before executing on big datasets

Jose - will also have Jupyter notebook capability (like GUODA had). Also Spark- and Flink-based for sure. Discussion about not depending on mesos in anyway; is YARN enough?

Jorrit - YARN is good

Jorrit - regarding memory requirements https://spark.apache.org/docs/latest/hardware-provisioning.html . Ideally we can fit everything into memory

Jose - will definitely have more memory; trying to find sweet spot of price-performance ratio while meeting minimum requirements

Jorrit - need to consider horizontal vs. vertical -- more drives means more IO, same for memory. Maybe fewer but beefier nodes is good, should be able to add more if needed

Jorrit - would be nice to have archive in addition to cluster. A bunch of spinning disks is pretty cheap, 4-5 TB is probably sufficient, network IO is important

Jose - archive should be independent from SOBAMI, so we can work on this in parallel

Jose - there's a lot of chatter around digital specimen object and digital objects. 

Jose - related to the paper #1 - a friendly reviewer suggested to strike a more positive tone and re-ensure users of biodiversity data of the value of the datasets coming out of these networks. Related to GBIF / iDigBio ~ recurring confusions between DOIs for datasets that are downloaded vs DOIs for provider hosted datasets. Suggest to clarify which dois. 

Jorrit - disconnecting the DOI from the URL is probably a good idea

Jose - how to best present this in connection to the organization in which content drift and link rot was observed. Some candidate titles
 a. Use of content-based identifiers in a DOI world (or with digital objects)
 b. Requirements of content-based identifier systems
 c. Data provenance and identification: a synergistic approach
 d. Using content-based identifiers to detect data duplication
 
Jose - regarding a; we have concepts of DOIs and also content-based identifiers, is there any way we can reconcile these two perspectives? A combination of the two (maybe making some compromises) that is better than using either identification scheme on its own? Useful article -- http://www.cnri.reston.va.us/papers/OverviewDigitalObjectArchitecture.pdf
 
Jose - regarding b; may broaden our scope (there are probably several content-based identifier systems out there, outside of biodiversity dataset tracking). Paskin paper also discusses other types of content-based identifiers

Jorrit - maybe one paper can cover all of a, b, c; DOIs are social constructs, content-based identifiers are technical constructs, provenance is the bridge between the two

Jose - regarding d; variation of content drift and similarity -- it's possible that, even though two datasets are distinct (by hash), they really contain the same information. Could be a method of blocking for entity resolution

Jorrit - this is essentially blocking algorithms (putting similar-ish things together), e.g. group datasets that share some specific feature but are not necessarily the same. Provenance can be used to find those blocking features

Jose - it's possible to have a huge number of nodes self-organized on the basis of metrics. Suppose we have a zillion datasets and want to toss in one more, and want to know which existing datasets are similar to the new one. There's a distirbuted algorithm for finding nodes that should exist in similar "neighborhoods". This is particularly useful for our purposes since (latest versions of) datasets are constantly changing, and the algorithm allows the neighborhoods to shift over time and as new data is ingested (it's self-maintaining). Whatever metric is used could even be based on semantics (T-Man algorithm, see http://www.inf.u-szeged.hu/~jelasity/cikkek/esoa05.pdf [Jelasity, 2006. T-Man: Gossip-based Overlay Topology Management])

Jose - biodiversity data is relatively "clean" compared to other sciences/domains, so similarities based on DWCA terms might be easier than when approaching other domains. Something that works on semantic information could allow us to explore data navigation that existing e.g. SQL queries can't do. Might even reference various taxonomic backbones when determining similarity (e.g. taxonomic distance) or looking for general patterns

Jorrit - there's a need for easily enabling multiple taxonomic interpretations when looking at the same dataset

Jose - should have a meeting with Deb Paul to talk about the abstract to get us all on the same page

Michael - https://arxiv.org/pdf/1407.3191.pdf,  A Comparison of Blocking Methods for Record Linkage. Rebecca C. Steorts, Samuel L. Ventura, Mauricio Sadinle, Stephen E. Fienberg . July 14, 2014. 
