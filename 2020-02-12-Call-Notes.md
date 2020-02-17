previous notes https://github.com/bio-linker/organization/wiki/2020-02-05-Call-Notes 

## Date / Time 
12 Feb 2020 14:00 EST (Wed) 

video/voice @ https://ufl.zoom.us/j/389577723 (meeting ID: 389-577-723)

notes @ https://pad.carpentries.org/collab 

## Attendees 
Jorrit, Jose, Michael

 ## Agenda  
1. previous action items 
1. Plan conference agenda and abstract submission
* idigbio-summit-TDWG Sept 2020 (deadline March 31 2020) 
* Digital Data in Biodiversity Research (June 2020) 
1. discuss how to use Open Science Framework (see https://osf.io/ck275/ )
1. discuss recently discovered Preston bug https://github.com/bio-guoda/preston/issues/32 - root cause + monitoring + future prevention
1. outline agenda of conference dates (abstract deadlines + conferences date + who's going)
1. paper #2: "Toward Reliable Digital Natural History Specimen Object References" - Connect NSid / Digital Specimen Object to our research questions
1. Plan communications around "Toward Reliable Biodiversity Dataset References" (e.g., see https://discourse.gbif.org/t/toward-reliable-biodiversity-dataset-references/1637/4 )
1. Define research activities/goals for spring 2020 (e.g., NSid, paper on digital specimen referencing)
1. Discuss follow-up grant opportunities
1. Infrastructure commitments / update (e.g., DwC-A corpus, Preston observatories, performance, deeplinker domain migration, https://linker.bio instead of https://deeplinker.bio )

## Action Items
1. (Michael) - resubmit paper to Ecological Informatics 
1. (Michael) - add additional test case for XML detection + RSS parsing (increase test coverage)
1. (Jorrit/Michael) - add support for recording RSS parse activities in provenance log (new feature)
1. (Michael) - regenerate figures after applying patch (?) / if the overlap iDigBio registered data with GBIF, we can patch the provenance logs. If not, we might have to consider to drop the figure or exclude period July-October 2019 .  
1. (Michael) - organize pair programming (look it up!) work session to address above (2/17 at 11am EST / 8am PST)
1. (Jorrit) - check into having blank nodes trigger crawls in Preston (e.g., echo "<https://search.idigbio.org/v2/search/publishers> <http://purl.org/pav/hasVersion> _:a0d1d348-da33-40c1-b9e2-76f994525cfc ." | preston process )
1. (Jose, Michael, ongoing) - implement OSF-based communication for meeting notes, papers etc.  "everything" related to our interactions.
1. (Jose, Michael, Jorrit, ongoing) What is needed to redo the "Toward Reliable ..." paper so that it applies to individual digital specimen object? Can we write a paper "Toward Reliable Digtal specimen object references" ? Use https://drive.google.com/drive/folders/1WErBo2AJSC8GrY43PnciEcN8hq7Fds2N?usp=sharing to share ideas.
1. (Jorrit, ongoing) NSF directorates / programs for future grants
1. (Michael, done) consider adding clarification to Elliott2020 paper for what is being hashed. 

## Note 

Michael  - I gave 45 minute presentation at 10 Feb 2020 iDigbio monthly luncheon meeting. For slides, see [...]  - Dr Pam Soltis attended. iDigBio IT were there. 

Jorrit -  any main question?

Michael - mainly questions related hashing method and discussion around DOIs (e.g., "why is citing a doi not enough?"). Would consider to add example of eBird hash in hash-archive.org and use "content-uri" instead of "hash-uri". 

Jorrit - related to https://github.com/bio-guoda/preston/issues/32 - we know the root cause. Question is: how to prevent this in the future : automated detected and manual inspection. How does this impact the paper? Why don't the figure clearly show that there's fewer dataset being tracked?

Michael - you wrote a little script to separate the idigbio from the idigbio/gbif/idigbio :https://github.com/bio-guoda/preston-scripts/tree/master/query .

Jorrit - the reason why the figure 2D in the paper do not show a dramatic change is because the download activities from GBIF datasets that also were registered with iDigBio where included. This is because the dataset download activity was associated with the overall crawl and not the specific RSS feed. 

Michael - I propose to introduce an event to describe parsing of the RSS feed files. Then link resuling download activities to this parse activity. This is similar to how a registry crawl is linked to individual download events. We are modeling hierarchical download events. 

Jorrit - Specifically, we need to fix line https://github.com/bio-guoda/preston-scripts/blob/master/query/select-idigbio.sparql#L20 to associate the download activity to a specific RSS parse activity.

Michael - How we make sure to update the paper in submission with the fixed figures?

Jorrit - Suggest to make sure that the published version will contain the updated figures.

Michael - Agree.

Jorrit - I worked on some architecture concepts around Content Registries and Content Repositories. In context of conversation with https://github.com/cboettig/contenturi . 

Jorrit - An R package for handling referencing via hash URIs https://github.com/globalbioticinteractions/globalbioticinteractions/tree/master/eol-globi-cache/src/main/java/org/globalbioticinteractions/content 

Jorrit -  Doing some related work in the context of patient healtchcare records, see figure at (https://wiki.ihe.net/index.php/Cross-Enterprise_Document_Sharing). Content registry lets you register stuff and resolve things. When resolving a URI, it returns a stream of content provenance. When registering content, returns provenance detailing the registration. 

Jorrit - Content stores "provide and register" at the same time, similar to "preston process", which stores input,(processes it), then registers it. In a preston instance, the registry and repository are one. The query between the consumer and the registry involves digging through provenance logs. We need an interface on top of provenance logs to implement a registry. Only difference between hash-archive.org and our provenance logs is that hash-archive.org has a UI.

Jorrit - DocumentSource is the entity that calls provideAndRegister (in ContentStore)

Jorrit - We are building vocabulary to explain the different roles (of preston) and what's needed to implement/deploy

Jorrit - "pins" used in R can be implemented using the content source/store/registry/consumer architecture

Michael - most pressing is to address the iDigBio RSS issue.