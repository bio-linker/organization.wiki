previous notes https://github.com/bio-linker/organization/wiki/2020-02-12-Call-Notes 

## Date / Time 
19 Feb 2020 14:00 EST (Wed) 

video/voice @ https://ufl.zoom.us/j/389577723 (meeting ID: 389-577-723)

notes @ https://pad.carpentries.org/collab 

## Attendees 
Jorrit, Jose, Michael

 ## Agenda  
1. previous action items 
1. Plan conference agenda, abstract submission and attendance
      * SPNCH Edinburgh June 2020 - (deadline passed, abstract submitted)

    * idigbio-summit-TDWG Sept 2020 (deadline March 31 2020) 

    * Digital Data in Biodiversity Research (June 2020, deadline 24 April 2020) 

1. discuss recently discovered Preston bug https://github.com/bio-guoda/preston/issues/32 - root cause + monitoring + future prevention
1. update on R package related to "preston" content tracking: https://github.com/cboettig/contenturi .
1. paper #2: "Toward Reliable Digital Natural History Specimen Object References" - Connect NSid / Digital Specimen Object to our research questions
1. Infrastructure commitments / update (e.g., DwC-A corpus, Preston observatories, performance, deeplinker domain migration, https://linker.bio instead of https://deeplinker.bio )
1. update on paper #1 "Toward Reliable Biodiversity Dataset References" 
1. Define research activities/goals for spring 2020 (e.g., NSid, paper on digital specimen referencing)
1. Discuss follow-up grant opportunities
1. Come up with infrastrure shopping list + proposals to do "cloud" service instead of hosting machines at ACIS. 


## Action Items
1. (Michael, ongoing) - publish 10 Feb 2020 presentation to iDigBio folks on OSF. 
1. (Michael, done) - add additional test case for XML detection + RSS parsing (increase test coverage)
1. (Jorrit/Michael, ongoing) - add support for recording RSS parse activities in provenance log (new feature)
1. (Michael, ongoing) - regenerate figures after applying patch (?) / if the overlap iDigBio registered data with GBIF, we can patch the provenance logs. If not, we might have to consider to drop the figure or exclude period July-October 2019 .  
1. (Michael, done) - organize pair programming (look it up!) work session to address above (2/17 at 11am EST / 8am PST)
1. (Michael) - add a new feature request to allow online-enable reprocessing of preston provenance logs. 
1. (Jorrit, done) - check into having blank nodes trigger crawls in Preston (e.g., echo "<https://search.idigbio.org/v2/search/publishers> <http://purl.org/pav/hasVersion> _:a0d1d348-da33-40c1-b9e2-76f994525cfc ." | preston process )
1. (Jose, Michael, done) - implement OSF-based communication for meeting notes, papers etc.  "everything" related to our interactions.
1. (Jose, Michael, Jorrit, ongoing) What is needed to redo the "Toward Reliable ..." paper so that it applies to individual digital specimen object? Can we write a paper "Toward Reliable Digtal specimen object references" ? Use https://drive.google.com/drive/folders/1WErBo2AJSC8GrY43PnciEcN8hq7Fds2N?usp=sharing to share ideas.
1. (Jorrit, ongoing) NSF directorates / programs for future grants
1. (Michael, done) consider adding clarification to Elliott2020 paper for what is being hashed. 
1. (Jose) to look into the travel budget and see whether either Jorrit can attend Digital Data in Biodiversity research.

## Notes

Jose - about the SPNCH abstract - two parts - first part relates EAGER work, second part relates to Deb-Jose relations. Centered around the digital specimen objects - we can share results during that presentation. Abstract doesn't commit to anything. 

Jorrit - Was hoping to also make a reference to past our work on reliable dataset references. 

Jorrit - At last SPNCH, I presented on how/why current references are rotten. We should mention our work on reliable referencing as follow up. Identifying specimen objects is very closely related to identifying datasets.

Jorrit - I ran Preston with RSS fix and counted all unique URLs with associated versions (excluding ones that aren't publishing data) and did notice ~1000s of URLs that were added. There definitely is stuff in iDigBio that is not in GBIF.

Jorrit - my involvement is scheduled to end in September; need to prioritize what to work on. Spreading the word? Finding grants? Programming?

Jose - we need to "stars to align" - possibility - if we have ideas + preliminary results + non-EAGER 15 page proposal . Research proposal , not development proposal . Digital object identifier. 

Jorrit - two main threads: 1) looking into the future: how do we keep track of the information related to a digital specimen, 2) how do we operationalize the tracking of datasets with the technology we have now. Different but related objectives. Need to keep up #2 or risk all of the observatory work going away. Any thoughts on funding programs for supporting/communicating the operational side?

Jose - Discco is looking into digital specimen objects and seeking buyin from ALA, iDigBio, GBIF . We should look at this as a data science project - come up with methods and validate them in some specific context. For the computer science directorate for prototype is sufficient, operationalization not necessary  / bio directorate might be more interested in operationalization. 

Jose - in short: it's not the DOI that's the problem, it's the coupling of DOIs with URLs. If each dataset version were given a DOI, content drift would go away.

Jorrit - maybe we can use this as a topic for upcoming conferences: "it's okay to use DOIs as long as you follow a few guidelines", maybe a more socially acceptible approach

Jose - when creating an identifier: 1) how do you make it up, 2) how do you associate it to a specific object, 3) how do you resolve it back to that object. DOIs do all these, maybe we can qualify the pros/cons in this context

Jose: re: social science - suggest to look into "data pass social sciences" (http://www.data-pass.org/)- has best practices for data citations - question: how to make sure that cited data is unchanged? answer: we use community doi-based versions best practice. "data cite" was also mention - https://datacite.org .  

Jorrit - https://data-pass.org -  http://www.data-pass.org/sites/default/files/201909_nsf_effective_practices_for_data.pdf

Jose - suggest to find overlap with the data-pass.org and look beyond the biodiversity data use case. See figure at http://www.data-pass.org/citations.html

Jorrit - https://github.com/cboettig/contenturi - an R package being developed (Jorrit is involved) that uses Preston concepts, and will open them up to a much larger community (rOpenSci) that includes biodiversity folks. Might even be able to give EAGER project credit for contributing core ideas.

Jose - suggest to Jorrit to formalize the relation between https://github.com/cboettig/contenturi  and the EAGER projects - the package could become a building block of data management. Now that we have the ability to track datasets across / with XX you can now build the capabilities. Please let me know before next week. 

Jorrit - good current use case for this is "pinning", an operation done to make sure you can re-run your analysis.

Jose - all I need is to summarize work done by EAGER based on preston and leading to a charactization of unreliable rereferences, we proposed an alternate mechanism to ensure that  . . . .software developed has become a module in ropensci . contenturi . ~ sell the idea building on top of this package for data management. Then welcome a proposal on NSF.  Am meeting with NSF program manager on Monday 24 February 2020. 
Meeting link : http://smartci.sci.utah.edu/index.php

Jorrit - 
* SPNCH Edinburgh June 2020 - (deadline passed, abstract submitted)
* idigbio-summit-TDWG Sept 2020, Washington (deadline March 31 2020) - Michael, Jorrit, Jose will attended. Has to go anyway - Jorrit parts of TCN Parasite - we should have a paper / presentation abstract, Michael  
* Digital Data in Biodiversity Research @ Indiana  (June 2020) - unresolved Gil Nelson wants me to go all. 

Jorrit - I'd be open presenting at Digital Data in Biodiversity Research.

Jose - cover one trip to digital data conference / cover one trip to SPNCH  / two summit / excluding Jose 'cause you're already covered.

Jorrit - switching to infrastructure - it takes a long time to move data from A to B, and it takes a long time to preprocess data for working at scale (>1 week). Before Sept., we may only have 1 month to do work, then 6 months for the paper. And we still need infrastructure

Jose - we are short of people / I am having more problem with people time then machine resources. If you given access to the resource do the rest / cloud or another / then it removes the challenge of finding folks.  E.g., Cameleon (Texas Austin/ Arogone national lab) and cloud lab .They don't do persistence.  JetStream allows for persistent VMs. JetStream hosted by Indiana.  Another possiblity ~ commercial cloud what is the cost. 

Jorrit - domain names: ACIS owns guoda.bio, linker.bio, deeplinker.bio. Are they here to stay? Since we're referencing them more and more, it'd be nice to keep them around for several years.

Jose - I am okay keeping the domain around for as long as the ACIS lab is under my direction. After that, I'd happy to transfer ownership to someone else. 

<Jose leaves>

Jorrit - been referring to "download events" as "hash generation events"

Jorrit - start with test cases to define whatever it is we need to do, then try to meet those requirements with the simplest solution

Jorrit - need to keep UUID of activity that started crawl. Need to keep that around to associate UUID with download events. In order to start a process, you need to know the UUID of the current process. Preston creates the first process UUID, the only with no parent. This creates a process tree, conceptually. But right now there's no branching.

Jorrit - test-driven development will help. Good design should result in simple test cases. So next step is to write a test case. A parser and a fill-in-the-blanker, and the output is something that contains the statement "this generation event was started by this parse event"

Jorrit - start writing test back-wards: the expected result should contain "<some generation uuid> <wasInformedBy> <some parse uuid> ." but also "<some generation uuid> <endedAt> <some date>. " backtrack to define parse processor and the process that "fills in the blank". Prase processor does: 
1. get a something by hash uri
2. parse that something
3. emit generation activities related to locations that are in the parsed content ( <some generation uuid> <uses> <some url>. <some generation uuid> <generates> <_:blank> / <some url> <hasVersion> <_:blank> )
4. archiver process fills in the blank and closes the generation event by adding "<some generation uuid> <endedAtTime> <2020-02-19T0....>^^date . . . . " in addition to emitted <some generation uuid> <generated?> <hash://sha256/....> . 

Michael - parse processer start both parse and generation events. parse processor ends the parse event, but leave the generation event to be closed by the archiver process. 

Jorrit - two test cases: 1) the parser emits a request with a blank, 2) the archiver fills the blank and ends the activity

